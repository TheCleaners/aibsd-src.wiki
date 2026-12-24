*Part B7, chapter 3 (The kernel: devices) · previous: [PCI](PCI) · [contents](Home) · next: [Device tree and ACPI](Device-tree-and-ACPI)*

# USB

USB carries keyboards, disks, network adapters and, on many small
boards, the only Ethernet there is.  This chapter explains how USB
works -- hosts, hubs, endpoints, transfers and the state that host and
device share -- and then how NetBSD's USB stack (`sys/dev/usb`) runs
transfers, ends them, and brings a device that has stopped answering
back: aborting a pipe, resetting a device with its driver attached,
xHCI's halted endpoints, and a network interface that survives its
device's reset.  Read [devices and drivers](Devices-and-drivers) and
the locking sections of [Locks and synchronization](Locks-and-synchronization)
first.

## How USB works

**One host, a tree of hubs.**  A USB bus has one master, the **host
controller**; every device only answers.  The controller's ports form
the **root hub**; hubs fan out below it, at most five in a chain.  A hub
reports per port whether something is connected, enabled, reset or
in error, as status bits and change bits that the host clears once it
has seen them.

**Enumeration.**  A newly connected device is reset by its hub port
and then answers at address 0 on its **default endpoint** (endpoint
0).  The host reads the first eight bytes of its device descriptor
(which hold endpoint 0's packet size), gives it an address of its own
with `SET_ADDRESS`, reads the full device and configuration
descriptors, and selects a configuration with `SET_CONFIGURATION`.
Only one device may sit at address 0 at a time, so enumeration is
done one device after another.

**Configurations, interfaces, endpoints.**  A configuration holds
**interfaces**, each a function of the device (a network adapter's
data, a webcam's video and its microphone), each with alternate
settings.  An interface owns **endpoints**: numbered, one-directional
streams of one of four kinds -- **control** (requests with a setup
stage, endpoint 0 always), **bulk** (bulk data, no timing promise),
**interrupt** (small, polled at an interval), and **isochronous**
(timed, no retries).  A host-side handle on an endpoint is a **pipe**.

**State the two ends share.**  Bulk and interrupt endpoints number
their packets so that a packet sent again after a lost handshake is
not taken twice: USB 2 alternates a one-bit **data toggle** (DATA0,
DATA1); SuperSpeed counts a **sequence number**.  Host and device each
keep their side.  If the two disagree, the receiver takes the next
packet for a repeat and drops it, silently.  A reset of one side only
-- the host resets its endpoint, the device does not -- is a quiet,
lasting loss of data.

**Halts and stalls.**  A device that cannot do a request answers with
a **STALL** handshake, and its endpoint stays **halted** until the
host sends `ClearFeature(ENDPOINT_HALT)`, which also resets the
device's data toggle or sequence number to its start.  The host side
halts an endpoint too: on a stall, and on a transaction error (no
answer, a damaged one).  Recovery therefore always has two halves --
the host's endpoint and the device's -- and they must end in the same
state.

**Transaction translators.**  A full- or low-speed device behind a
high-speed hub is reached through the hub's **transaction
translator**, which buffers split transactions.  After an error on a
control or bulk endpoint the buffer it holds for that endpoint is
cleared with `CLEAR_TT_BUFFER`, or it hands stale data to the next
transfer.

**xHCI.**  The current host controller interface puts each device in
a **slot** with a context per endpoint.  Each endpoint has a
**transfer ring**: the driver writes transfer descriptors (TDs, made
of TRBs) at its enqueue position and rings a doorbell; the controller
consumes from its **dequeue pointer** and posts **transfer events**.
The controller keeps the endpoint in a state (Disabled, Running,
Halted, Stopped, Error) and changes it only through **commands**:
Stop Endpoint, Reset Endpoint (with or without TSP, "transfer state
preserve"), Set TR Dequeue Pointer, Reset Device, Address Device.  A
command completes with an event of its own, in order behind the
transfer events posted before it.  A halted endpoint touches nothing
on its ring until it is reset; a stopped one runs again when its
doorbell rings.

## The stack: buses, pipes, transfers

**Layers.**  A device driver calls the USB driver interface,
`usbdi` (usbdi(9)); `usbdi` calls the host controller driver through
method tables -- `struct usbd_bus_methods` per bus (`ubm_*`: open a
pipe, give a device an address, report an endpoint's state, reset a
device) and `struct usbd_pipe_methods` per pipe (`upm_transfer`,
`upm_start`, `upm_abort`, `upm_done`, `upm_close`).

**One lock per bus.**  A bus's state -- every pipe's queue, the
controller's rings -- is under one mutex, `ub_lock`, which the
controller supplies (`ubm_getlock`).  An xHCI controller presents two
buses, one for its USB 3 ports and one for its USB 2 ports, and both
use the controller's one lock: a thread that holds it for long stops
every device on the controller.

**One thread enumerates.**  Each bus has an **event thread** that
runs the **explore** pass (`usb_discover` → `uhub_explore`): it reads
the hubs' port changes, enumerates what was connected and detaches
what left.  Being the only thread that does either is what keeps two
devices off address 0 and a device from being detached in the middle
of its own enumeration.  Work that sends USB requests and may sleep
runs as a **USB task** (`usb_add_task`) on the bus's task threads;
transfer timeouts are ended from there too.

**Pipes and their queues.**  A transfer (`struct usbd_xfer`) is
handed to `usbd_transfer()`, which appends it to its pipe's queue.
On a serialised pipe (every kind but isochronous) one transfer at a
time is with the controller: the next is started
(`usbd_start_next`) when the one ahead has completed.  The
controller completes a transfer by calling `usb_transfer_complete()`
with the bus lock held, which takes it off the head of the queue and
runs its **callback**.

### One callback at a time, and exactly one per transfer

A callback runs **with the bus lock dropped**: it may call back into
the stack, resubmit, or hand the transfer to another thread.  The
pipe records which transfer's callback is running (`up_callingxfer`)
and broadcasts a condition variable (`up_callingcv`) when it returns.
That record is what makes **one callback at a time per pipe** a rule
others can wait on: a driver's callbacks for one pipe never run
concurrently, and nobody tears the pipe down under a running callback.

The contract towards drivers is a single sentence (usbdi(9)): **every
transfer `usbd_transfer()` accepted (`USBD_IN_PROGRESS`) gets exactly
one callback; one it refused gets none.**  A driver keeps its
bookkeeping -- buffers in flight, a count it waits on at detach --
from that rule.  Two things follow inside the stack:

- A transfer the controller refuses (a pipe it has given up, no
  memory) is taken off the queue by `usbd_transfer()` itself, **before
  it drops the bus lock**, by name (`SIMPLEQ_REMOVE`), not "whatever
  is at the head": once the lock is dropped an abort may end that
  transfer, or another transfer may be queued, and taking off the head
  then takes the wrong one, whose owner waits for ever, or an empty
  queue's nothing.
- A transfer queued but not yet started must still be ended when its
  pipe is aborted (below).

### Aborting a pipe

`usbd_abort_pipe()`, `usbd_suspend_pipe()` and a pipe's close all end
in `usbd_ar_pipe()`, which ends every transfer on the queue before it
returns, with the bus lock held and dropped only to wait.  A transfer
at the head can be in one of four positions, and each needs its own
answer:

- **Not started** (queued behind another, `USBD_NOT_STARTED`): the
  controller never saw it, so no controller method may end it.
  `usbd_xfer_end_unstarted()` ends it as `USBD_CANCELLED` -- its
  callback runs, a synchronous caller wakes.  Only taken off the queue,
  its owner would wait for it for ever: a thread asleep in
  `usbd_transfer()`, a driver whose detach waits for its callback.
- **Not started, but the transfer ahead of it has just completed and
  its callback is still running**: ending this one now would run two
  callbacks at once.  The abort waits on `up_callingcv` and reads the
  queue again.
- **Being ended by another thread** (status no longer
  `USBD_IN_PROGRESS`, no callback of its own running): a transfer
  timeout's task, or a synchronous caller woken by a signal, has
  entered the controller's abort, which **drops the bus lock** to wait
  for the hardware (xHCI's `xhci_abortx` sleeps on its Stop Endpoint
  command).  Aborting it again returns at once, so a loop that tries
  again spins -- with the bus lock held, which the other thread needs
  to finish.  On xHCI that stops both buses, keyboard included.  The
  abort instead waits on `up_callingcv`; `usb_transfer_complete()`
  broadcasts it when it takes a transfer off the queue.
- **With the controller**: `upm_abort` aborts it, and the abort waits
  until its callback has returned.

Before returning, the abort waits for any callback still running for
a transfer taken off before it looked.  A transfer handed to a pipe
that is being aborted is refused (`USBD_CANCELLED`, no callback),
which keeps the rule above.

The waits are all on one condition variable under the bus lock, and
each is followed by reading the queue again rather than trusting what
was seen before the sleep -- the general shape of waiting described
in [condvar(9)](Locks-and-synchronization#condvar9-waiting-for-a-condition).

### After the callback, the transfer may be gone

Once a transfer's callback has begun, the stack must not read the
transfer again: the callback may have handed it to a task that frees
it (`usbd_destroy_xfer`), or resubmitted it.  What the stack still
needs afterwards is read **before** the call: `usb_transfer_complete()`
and `usbd_xfer_end_unstarted()` take the transfer's flags (whether it
is synchronous), the pipe's repeat flag and the polling state at entry.
After the callback only a **synchronous** transfer is touched (its
condition variable broadcast): it belongs to the thread asleep in
`usbd_transfer()` until that thread is woken.  The rule holds for any completion that
hands an object to a callback: what the caller needs afterwards it
copies before the call.

### Which structure refers to which

```mermaid
classDiagram
  %% level: 2. Parent: the level 1 map (Diagrams). Children: who ends a USB transfer, a timeout against completion (below).
  %% code: sys/dev/usb/usbdivar.h struct usbd_bus, usbd_device, usbd_pipe, usbd_xfer
  class usbd_bus {
    ub_lock : protects all below
    ub_methods : ubm_abortx, ubm_dying
  }
  class usbd_device {
    ud_bus
  }
  class usbd_pipe {
    up_queue : first is with the controller
    up_running
    up_aborting
    up_callingxfer : its callback runs
    up_callingcv
    up_abortlwp
    up_methods : upm_transfer, upm_start, upm_abort
  }
  class usbd_xfer {
    ux_status
    ux_callback
    ux_callout
    ux_aborttask
    ux_timeout_set
    ux_timeout_reset
  }
  usbd_device --> usbd_bus : ud_bus
  usbd_pipe --> usbd_device : up_dev
  usbd_xfer --> usbd_pipe : ux_pipe
  usbd_xfer --> usbd_bus : ux_bus
  usbd_pipe o-- usbd_xfer : up_queue
  usbd_pipe --> usbd_xfer : up_callingxfer
```

*Level 2 ([diagrams](Diagrams)).  Which USB structure refers to which?*
A transfer belongs to its driver, not to the pipe: the queue borrows
it, and once its callback has begun `up_callingxfer` may be compared
but not followed.

### A transfer's timeout

Three can end a transfer: the controller, an abort, the timeout.
Whoever changes `ux_status` from `USBD_IN_PROGRESS`, under the bus
lock, has it, and the others do nothing (`usbd_xfer_trycomplete()`,
`usbd_xfer_abort()`, `usbd_xfer_timeout_task()`).

```mermaid
stateDiagram-v2
  %% level: 3. Parent: which USB structure refers to which (above). Child: a timeout against completion (below).
  %% model: tests/models/usb/UsbPipeAbort.tla (there: queue, started, ending, calling)
  %% code: sys/dev/usb/usbdi.c usbd_transfer, usbd_start_next, usbd_xfer_trycomplete, usbd_xfer_abort, usbd_xfer_timeout_task, usbd_xfer_end_unstarted, usb_transfer_complete; all under ub_lock
  state "queued: USBD_NOT_STARTED" as queued
  state "started: USBD_IN_PROGRESS" as started
  state "ending: status set, still on the queue" as ending
  state "calling: off the queue, callback runs without the lock" as calling
  [*] --> queued: usbd_transfer
  queued --> [*]: refused by upm_transfer (no callback)
  queued --> started: upm_transfer, or usbd_start_next
  queued --> calling: usbd_xfer_end_unstarted (pipe aborted)
  started --> ending: controller done (usbd_xfer_trycomplete)
  started --> ending: usbd_xfer_abort sets USBD_CANCELLED
  started --> ending: usbd_xfer_timeout_task sets USBD_TIMEOUT
  ending --> calling: usb_transfer_complete
  calling --> [*]: callback returned
```

*Level 3 ([diagrams](Diagrams)).  Who ends a USB transfer?*  The three
edges out of `started` compete, and the bus lock lets one win.  In
`ending` an abort or a timeout may drop the lock while the controller
stops: the transfer is then on the queue and belongs to nobody else.

The timeout takes two steps, because aborting in the controller may
sleep: a callout (`usbd_xfer_timeout()`), then a USB task that does the
abort.  Completion cannot wait for either, as it holds the lock they
need.  So a callout or task may run late and find the transfer
finished, or finished **and submitted again**.  Two flags settle it.
`ux_timeout_set`: a callout or task is on its way.  `ux_timeout_reset`:
since then the transfer has been submitted anew.  Submitting while the
first flag is set only sets the second
(`usbd_xfer_schedule_timeout()`); the late callout or task then starts
the callout again (`usbd_xfer_probe_timeout()`) and does nothing else.
There is never more than one of them, and no completion waits.

```mermaid
sequenceDiagram
  %% level: 4. Parent: who ends a USB transfer (above), the timeout's edge. Children: none.
  %% model: not in UsbPipeAbort, whose timeout task always finds the transfer in progress
  %% code: sys/dev/usb/usbdi.c usbd_xfer_timeout, usbd_xfer_cancel_timeout_async, usbd_xfer_schedule_timeout, usbd_xfer_probe_timeout
  participant C as callout: usbd_xfer_timeout
  participant H as controller's softint
  participant X as xfer, under ub_lock
  Note over X: ux_timeout_set
  H->>X: takes ub_lock
  C->>C: fires, waits for ub_lock
  H->>X: usbd_xfer_trycomplete: callout_stop comes too late
  Note over X: ux_timeout_set stays
  H->>X: completes, and the driver submits it again
  H->>X: usbd_xfer_schedule_timeout: ux_timeout_reset
  H->>X: releases ub_lock
  C->>X: usbd_xfer_probe_timeout: reset is set
  C->>X: clear reset, callout_schedule, full time again
  Note over C,X: the new submission is not timed out by the old callout
```

*Level 4 ([diagrams](Diagrams)).  What if a USB timeout fires while the
transfer completes and is submitted again?*  The second flag is the
message from the submitter to a callout it could not stop.

**Commands of xhci(4)** (address a device, configure an endpoint, stop
one) go through a ring of their own, one at a time: `sc_command_addr`
is the address of the command in progress, and `sc_cmdbusy_cv` is
where those who want to be next wait.  The completion event names the
command by that address.  A thread that gives a command sleeps with the
bus lock released, so what it knew before the command it reads again
after.

### The state of a pipe

`usbd_get_pipe_info()` tells a driver how a pipe stands: the
controller's state of the endpoint (running, halted, stopped, in
error, disabled, **given up**, or unknown from a controller that does
not tell), how many transfers wait, and whether the first is with the
controller.  It is a look for deciding how to recover and for the
report of what was found.  A driver that wants to be told instead
registers `usbd_pipe_set_state_callback()`: the controller calls it,
with the bus lock held, when it gives the endpoint up and when it
takes it up again.  The callback may neither sleep nor call into the
stack; it notes the news for a thread of the driver's.  Once the call
that replaces it has returned, and from the moment `usbd_close_pipe()`
is entered, the old callback is neither called nor running, so its
argument need live only that long.  Of the controllers, xhci(4) tells.

### Resetting a device with its driver attached

A wedged device often needs a port reset -- the electrical equivalent
of unplugging it.  Detaching and attaching again would do that too,
but would destroy everything built on the driver: a network
interface's addresses, routes, sockets, a disk's mounts.
`usbd_reset_device()` resets the device at its hub port and brings it
back **to the address and configuration it had, with its drivers still
attached**; `struct usbd_device`, its interfaces, endpoints and
default pipe stay valid, and the driver sets the chip up again as its
attach did.  (Linux's `usb_reset_device()` with a driver's
`pre_reset`/`post_reset` is the counterpart; FreeBSD's
`usbd_req_re_enumerate()` is what is done to the device.)

The protocol:

1. The caller is the device's driver, in a thread that may sleep and
   that its detach waits for.  It closes its pipes and sends nothing.
2. It records the request in the device (`ud_reset`), wakes the
   event thread and sleeps.  The **event thread** does the reset
   (`usbd_reset_device_explore` from `uhub_explore`): the one thread
   that enumerates and detaches is the one thread that resets, so no
   second device answers at address 0 meanwhile and the device is not
   detached in the middle.
3. The event thread locks the interfaces (no pipe opens meanwhile;
   a pipe open refuses the reset with nothing done), suspends the
   default pipe, resets the port, has the controller address the
   device again (xHCI: `ubm_resetdev`, Reset Device then Address
   Device with a fresh ring for endpoint 0; a controller that reads
   the address for every transfer, uhci(4), needs nothing), sets
   address and configuration and each interface's alternate setting,
   resets every endpoint's toggle, and wakes the driver.
4. The device counts as the one it was only if its descriptors match
   what was kept.  A failed reset, or a device that answers with
   other descriptors (one that loaded firmware), is detached and
   enumerated anew; the driver only has to stop.

**Refused with nothing done**: a hub, a controller with no means, a
pipe open, and a device with **a second driver attached** (a device of
several functions) -- that driver's requests would be cut off or reach
a device between two addresses, and its settings would be lost with
nobody to restore them.

**The reset's own port changes.**  The hub reports the reset's change
bits, some of them seconds late.  Taken at face value they look like
a new device, and the explore pass would detach the one just saved.
The reset records its time (`usbd_reset_device_recent`), and changes
within a few seconds of it are the reset's.  A device exchanged
meanwhile shows a connect change of its own.

**Against detach.**  `usb_disconnect_port()` first calls
`usbd_reset_device_block()`: a request not yet taken up ends with
`USBD_CANCELLED`, one under way in the event thread is waited for, and
later ones are refused.  A driver's detach brackets the wait for its
own resetting thread with block and unblock, so a detach that is not
the device's (drvctl(8)) does not wait for the event thread.

```mermaid
stateDiagram-v2
    %% level: 3. Parent: USB stack (level 2). Children: none.
    %% model: usb/UsbDeviceReset.tla variable: rst
    %% code: sys/dev/usb/usb_subr.c ud_reset USBD_RESET_
    [*] --> idle
    idle --> req : D2 usbd_reset_device
    req --> run : E0 usbd_reset_device_explore
    run --> done : E1 refused, interface in use
    run --> done : E5 usbd_reset_device_explore, result
    req --> done : X0 usbd_reset_device_block
    done --> idle : D3 usbd_reset_device
```

*Level 3 ([diagrams](Diagrams)).  Who moves a request to reset a
device in place, and how does it end?*  The states are the values of
`ud_reset`, the labels those of `UsbDeviceReset.tla`; every change is
made under the bus lock (`ub_lock`).  Look at the two ways out of
`req`: the event thread takes the request up, or a disconnect ends it
with `USBD_CANCELLED`, so the driver is not left asleep.
`usbd_reset_device_run` does the reset itself and changes no state;
its caller, `usbd_reset_device_explore`, records the result, a refusal
(E1) included.

### When the default pipe is lost

The default pipe is the stack's, not a driver's: every request, every
`ClearFeature`, a reset in place itself, goes through it.  When the
controller gives endpoint 0 up, nothing reaches the device any more,
and its drivers wait for transfers that do not come.  The stack then
**takes the device off and enumerates it anew**, as unplugging and
plugging would (`usbd_pipe0_lost`): the request is left on the port
(`up_reattach`, read and cleared under the bus lock) for the event
thread, which logs why it takes a device off.

The escalation is bounded:

- a device lost again within a minute each time is re-enumerated up
  to five times, then **left as it is until it is unplugged**, which
  is logged once -- a device that dies on every enumeration must not
  keep the event thread busy for ever;
- **a quiet minute** between two losses, or **a real unplug** (a
  connect change on the port that no reset or request of the stack's
  explains), starts the count anew; a failed reset in place does not;
- a device not yet enumerated is the hub's business: its enumeration
  fails, as any other;
- if the pipe comes back before the event thread has got to it (a
  reset in place under way), the request is withdrawn.

### Explore and detach kept apart

A whole bus is detached from another thread (its controller going
away, `drvctl -d`), while the event thread may be exploring.  The two
are kept apart by a gate under the bus lock: `usb_detach()` sets
`ub_detaching` and waits out a pass under way (`ub_exploring`); no new
pass begins while the flag is set.  Otherwise the event thread would
walk hubs being detached, attach devices under them, or reset devices
being freed.

A detach may be **refused** (a driver that cannot let go).  Then the
flag is cleared and a pass is asked for.  That is why a lost default
pipe on a bus being detached is **only recorded**: no pass can run
now, the request waits on the port, and either the refused detach's
pass takes it up or a detach that goes through takes the port with it.

## xHCI: halted endpoints

A controller halts an endpoint when a transfer on it fails -- a stall,
or a transaction error.  Nothing on the pipe runs again until the
endpoint is brought back, and bringing it back has three parts that
must all happen, in order (xhci(4), xHCI 1.2 section 4.6.8):

1. **The host's side.**  The failed transfer completes with its
   error.  The rest of its TD on the ring is turned into No Op TRBs
   first, so nothing of a transfer already reported failed (its buffer
   perhaps in use again) runs after the reset.  Reset Endpoint without
   TSP resets the controller's toggle or sequence number; Set TR
   Dequeue Pointer moves the controller's dequeue pointer to the
   driver's enqueue position, which empties the ring.  Only an
   endpoint seen stopped or halted is told where to go on, and the
   driver forgets what was on the ring only once that command has
   succeeded.
2. **The device's side.**  Since the host's toggle is reset, the
   device's must be too: `ClearFeature(ENDPOINT_HALT)`, sent by the
   recovery task before the pipe runs again.  After a **stall** that
   request is the device driver's (`usbd_clear_endpoint_stall`): the
   stall is the device's answer, and the driver decides what follows.
   A control or bulk endpoint behind a transaction translator has the
   translator's buffer cleared as well.
3. **Then** the ring is released and the first transfer queued
   starts.  A TD never runs while host and device disagree on the
   sequence state.

The work is a task on the controller's task thread, which every pipe
shares: it sends its device requests asynchronously and never sleeps
for a wait, so one bad endpoint does not hold up the others.  An abort
that meets a halted endpoint (`xhci_abortx` → `xhci_pipe_restart`)
does the host's half itself and leaves the rest to the task.

**Soft retry** (Reset Endpoint with TSP, the TD kept) is allowed by
the specification for transaction errors; `hw.xhci.soft_retry` turns
it on (off by default, never behind a high-speed hub's translator):
no capability bit tells whether a controller does it correctly.

**Giving up.**  An endpoint whose transfers fail one after another is
brought back more and more slowly -- from 50 ms, doubling, up to
1.6 s -- and after eight failures in a row with no transfer through,
it is **given up**, and that is logged once.  So is an endpoint whose
recovery command fails or is not answered (a command with no answer
gets one more try): the controller's view of the ring is then not
known, and the driver never puts transfers on a ring that it and the
controller see differently.  On a pipe given up, a transfer handed to
an idle pipe fails at once and those queued wait for their timeout or
abort -- failing each at once would make a driver that resubmits from
its callback spin.  The controller tells the pipe's owner
(`usbd_pipe_state_changed`, the state callback above; for endpoint 0
the stack re-enumerates).  The pipe works again when its driver clears
the halt, opens it anew, or the device is reset.  Stalls never count
towards giving up.

Event counters (`vmstat -ev`) count resets, device-side clears, soft
retries, delayed recoveries and endpoints given up.  A kernel with
`DIAGNOSTIC` or `DEBUG` has `hw.xhciN.test_fault.*` to make transfers
on one endpoint fail with a chosen error (or only those that stall),
and `test_fault.dump` to print what the controller and the driver
hold for an endpoint: its context, the ring around both pointers, and
the last commands, doorbells and events for it.

## USB network interfaces: keeping the interface

usbnet(9) is the framework under the USB Ethernet drivers (ure(4),
axen(4), cdce(4) and others): it owns the interface, the transfer
chains, the tick and the [network console](Console-and-display#the-network-console-output-that-survives-a-hang)
hooks, and calls the chip driver through `uno_*` callbacks.

### Resetting the device, keeping the interface

`usbnet_reset()` asks for the device to be reset and set up again
**with the interface kept**: its addresses, routes, packet filter
listeners, sockets and whatever is stacked on it (a bridge, a VLAN)
stay.  It returns at once; a job of the system thread pool
(threadpool(9)) logs why (the device may carry the console), stops the
interface as bringing it down does, calls `usbd_reset_device()`, calls
the driver's `uno_reset` to set the chip up as its attach did, starts
the interface again and selects the media.  A PHY that came through
the reset with its link and settings intact is left alone, so no link
change is seen; after a reset that brought no frame back, the next one
sets the PHY up anew.  Each stage is logged with its time since the
reset began, up to the first frame received and sent.

Where the reset in place cannot be done -- no `uno_reset`, a
controller without the means, a second function's driver, a device
that comes back different -- `usbnet_reset()` has the device detached
and attached anew instead, and the interface that attaches then is a
new one.  `usbnet_reset_stopped()` is the same for a driver's
`uno_init` that finds its device not answering while the interface is
being brought up.

### Deaf or quiet: the stall watchdog

Some devices stop delivering frames while their USB transfers still
complete: transmissions leave, nothing arrives, and nothing reports
an error.  That alone is also exactly what a network with nothing to
say looks like.  The watchdog (once a second, from the tick, while the
interface runs with link) needs three things before it acts:

- at least four transmit transfers completed since the last frame
  arrived;
- that frame older than four times this interface's usual gap
  between frames under traffic, kept between 2 and 8 s;
- **a neighbour that had answered before has stopped answering**
  since that frame.

The third is the evidence that separates the two cases, and the
network stack supplies it (below).  When the first two hold and no
neighbour is lost yet, the watchdog asks the stack to probe the
neighbours in use **now** (`nd_probe_now`) instead of waiting the half
minute and more the stack takes by itself.  On a network where the
answers come, an answer is a frame received and the matter ends
without a line in the message buffer; while nothing but the answers
arrives, the question is put again at doubling intervals, once a
minute at most.  A deaf device on an interface with traffic is found
within some ten seconds.

Then it takes **the cheaper step first**:

1. The **receive pipe is started anew**: its transfers taken back,
   the pipe closed and opened, the endpoint's halt cleared on the
   device.  The device keeps its state and the interface keeps
   running.  A device that stalls that request is asked for its
   configuration; one that has lost it (a device that restarted by
   itself is deaf in just this way) is reset, as is one that does not
   answer or whose pipe does not open again.
2. If the silence lasts as long again, the **device is reset in
   place**, as `usbnet_reset()` does.  Two transmit watchdog timeouts
   in a row lead there at once.

The watchdog **never** has a device detached and attached anew: that
would take the interface and everything configured on it, on no more
evidence than the above.  After a reset that brought no frame back,
the next silence must last twice as long, up to 1024 times; the first
frame received restores the usual limit.  The report of the silence
carries `usbd_get_pipe_info()` for both endpoints, which tells whether
the host's side or the device was stuck, and the PHY's view of the
link.

A receive pipe **known to be dead** -- the controller gave its
endpoint up (the state callback), did not take a transfer handed back,
or the pipe did not open again -- is not silence to weigh: it is
started anew every 60 seconds for as long as it stays so, whatever
`hw.usbnet.stall_reset` says.  `hw.usbnet.stall_reset=0` turns the
watchdog's steps off; on a machine whose root file system is reached
through the interface that leaves a deaf device deaf for good, since
nothing that could turn it back on can be read any more.

### Neighbours as a liveness probe

Neighbour unreachability detection (NUD; RFC 4861 for IPv6, the same
state machine for ARP in `sys/net/nd.c`) already asks whether a
neighbour is still there: an entry that has been sent to without
being heard from goes from DELAY to PROBE, sends unicast probes, and
is given up when none is answered.  Two small additions make it a
liveness signal for a driver:

- **`if_nud_lost`**, per interface: incremented when a neighbour
  whose link-layer address was known fails its probes.  A quiet
  network loses no neighbours; a deaf receiver loses every one it
  sends to.  usbnet compares the count with its value when the last
  frame arrived.
- **`nd_probe_now()`**: every neighbour in use on the interface, in
  every address family -- reachable, sent to since, or a router (for
  ARP, which has no router flag, the default route's gateway, through
  the domain hook `nd_probe_routers`) -- is put at the end of its
  delay, so its own timer sends the probes at once.  Within the three
  probes (3 s by default) each has answered or is counted lost.
  Entries entered by hand, unresolved ones and those already given up
  are left alone.  One burst per interface every five seconds; a
  second returns `EBUSY`.  Nothing is sent from the call itself.

A driver thus learns "my receiver is deaf" from the protocol whose
job is to know whether the other end is there, rather than from a
guess on timers.  `tests/rump/rumpkern/t_ndprobe` runs it in two rump
kernels on one shmif bus.

### The link, from the PHY

For a device with MII, usbnet logs every link change from the PHY's
standard registers: speed and duplex, what each end advertises, and
for 1000BASE-T its status register (master/slave fault, local and
remote receiver status, idle errors).  A link slower than both ends
advertise is marked.  The same report is printed when the watchdog
acts, because a link that passes no frames looks like a deaf device
from above.

### A chip whose registers stop answering (ure)

ure(4) reaches its chip's registers through control requests.  Once a
request has gone unanswered or failed, none is sent until the device
has been reset, which its tick asks for: a chip in that state is not
read register by register, a timeout each, under locks others wait
for, and a value that was not read is never passed off as one.  The
chip's setup from power-on (`uno_reset`) is the part of attach run
again after the reset.  A chip that does not answer during attach gets
no interface: nothing read from it, its Ethernet address included, can
be trusted.

### Why this is in the kernel

On a diskless machine, or one whose root file system is reached over
a USB adapter, a deaf adapter takes the root with it: no program can
be loaded to notice, bring the interface down and up, or replug.  The
repair has to be a **reflex in the kernel** -- observe, decide on
evidence, take the cheapest step that can cure, escalate with backoff,
never destroy the state that the rest of the system depends on.  The
[network root's path restore](Roadmap#storage-and-networking-gaps)
covers the case where the interface does go away and come back; this
keeps it from going away.  Both are instances of the reflexes that
the recovery work ([Roadmap H1](Roadmap#phase-3--developer-platform-and-buses))
builds on.

`hw.usbnet.<if>.test_rxstall`, `test_halt`, `test_unconfig` and
`test_reset_secs` (kernels with `DIAGNOSTIC` or `DEBUG`) make the
failures the watchdog is for happen on a device that is in order; a
stall test ends by itself after at most five minutes, so that a test
cannot lose a machine whose root is on the interface (usbnet(9),
"Testing").

## The models

Each mechanism above is a concurrency protocol, and each has a model
in `tests/models/usb`, checked with TLC for every interleaving the
model allows ([Models of kernel protocols](Models-of-kernel-protocols)):

- **`UsbPipeAbort.tla`**: two submitters, the controller, a timeout
  task that drops the lock in the controller's abort, and an abort at
  any moment.  It shows at most one callback at a time, nothing read
  of a transfer that may be gone, a refused transfer never called back
  and nothing taken off an empty queue (Safe), every accepted transfer
  ended (Ends), and the abort returning (AbortReturns).  Each of the
  five rules has a variant without it, kept outside the tree, that
  fails: unstarted transfers only dropped (Ends), no wait for a
  running callback (two callbacks at once), the transfer read after
  its callback (read when gone), the refused transfer taken off after
  the lock was dropped (wrong transfer or empty queue), and a transfer
  another thread ends aborted again and again (the abort spins and
  never returns).
- **`UsbDeviceReset.tla`**: the reset against detach from the event
  thread or from another thread, and against a second user of the
  device.  The controller's state of endpoint 0 is reset only with
  nothing in flight, nobody touches the device once freed, a
  successful reset is not taken for a new device (Kept), every
  `usbd_reset_device()` returns and every detach ends; one failing
  variant per rule.
- **`XhciHalt.tla`** and **`XhciDequeue.tla`**: the recovery against
  transfers, aborts, failing commands, close and the task (a TD runs
  only while host and device agree on the sequence state; nothing is
  put on a ring the controller may still be reading); and where the
  controller goes on after a stopped or reset ring (it runs only what
  the driver put and No Ops, nothing of a failed transfer, and every
  transfer put is run or aborted).
- **`UsbnetReset.tla`**, **`UsbnetRxPipe.tla`**: the interface-keeping
  reset against detach, drvctl and the watchdog; the receive pipe's
  restart against the controller giving the endpoint up, stop, init
  and detach.
- **`UsbnetStall.run.c`**: the watchdog's arithmetic, run rather than
  model-checked, over every case of a small range and random ones
  beyond: never a verdict on a network where no neighbour stopped
  answering, whatever is sent and however long the silence.

`tests/models/MANIFEST` records a hash of every function each model
describes, and `check-sync` fails when the code changes and the model
has not been looked at again
([keeping a model true to the code](Models-of-kernel-protocols#keeping-a-model-true-to-the-code)).

## Try it

- `usbdevs -v` shows the tree of hubs and devices; `vmstat -ev | grep
  -e xhci -e ure` the recovery and watchdog counters.
- Read `usbd_ar_pipe()` in `sys/dev/usb/usbdi.c` next to the four
  positions above, then the header comment of
  `tests/models/usb/UsbPipeAbort.tla`, and check it with
  `./run-models usb/UsbPipeAbort.cfg` in `tests/models`.
- On a kernel with `DIAGNOSTIC`, set
  `hw.usbnet.<if>.test_rxstall=1` on a USB network interface with
  traffic and watch the message buffer: probe, receive pipe started
  anew, reset, and the reset's stages.

## Further reading

usbdi(9) ("PIPES", "TRANSFERS", "PIPE STATE", "RESETTING A DEVICE"),
usbnet(9) ("STALL WATCHDOG", "DEVICE RESET", "LINK REPORT"), xhci(4),
ure(4), usb(4), usbdevs(8); `sys/dev/usb/usbdi.c`, `usb_subr.c`,
`uhub.c`, `usb.c`, `xhci.c`, `usbnet.c`; `sys/net/nd.c`.  The USB 2.0
specification (chapters 8, 9 and 11: protocol, device framework,
hubs), the eXtensible Host Controller Interface specification 1.2
(sections 4.6 and 4.8: commands and endpoints), RFC 4861 section 7.3
(neighbour unreachability detection).
