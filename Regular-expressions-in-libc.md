*Part C, chapter 20 (Userland foundations) · previous: [String functions in libc](String-functions-in-libc) · [contents](Home) · next: [Headers and the standards modes](Headers-and-standards-modes)*

# Regular expressions in libc

`regcomp(3)` and `regexec(3)` serve `grep`, `sed`, `expr` and every
program that links them.  What a regular expression means is mostly fixed by POSIX
(XBD chapter 9), but the standard leaves a fringe implementation-defined
or undefined.  This chapter covers the engine behind the two calls
(aiBSD) and the rule that decides that fringe.

## The engine: TRE behind the POSIX calls (aiBSD)

libc's `regcomp` and `regexec` are TRE, the tagged-NFA matcher by Ville
Laurikari, imported in `external/bsd/tre` (BSD-2-Clause, `dist/`
pristine).  `lib/libc/regex/regtre.c` is the glue:

- It translates `<regex.h>`'s flags and error codes to TRE's and
  implements `REG_PEND` and `REG_STARTEND` itself.
- libc builds TRE's sources with its own configuration
  (`lib/libc/regex/tre`): every TRE name is renamed to `__libc_tre_*`
  (`tre/tre-names.h`) and hidden, and approximate matching is left out.
  A program that links libtre for TRE's own API (`agrep` does) gets a
  separate copy whose export list (`lib/tre.expsym`) carries only TRE's
  names, so it never takes `regcomp` over from libc.  A new TRE import
  must recheck the rename list against the objects' symbols.
- `regcomp` also finds a **required literal**: the longest run of
  ordinary characters that every match must contain, ignoring anything
  optional, repeated, bounded, grouped or inside an alternative.
  `regexec` first looks for it with `memmem(3)`, and a subject without
  it is rejected before the automaton runs.  Most lines `grep` and
  `sed` see fail that way, far faster than any matcher.  A byte search
  stands in for a character search only where a character's bytes
  cannot occur inside another character's, so the prefilter is used in
  single-byte locales and UTF-8, not in encodings like SJIS.

Bracket expressions follow the locale: an equivalence class
`[[=x=]]` takes every character with the primary collation weight of
`x` (in a French locale `[[=e=]]` matches `é` and `ë`), through the
same libc functions `fnmatch` uses ([Locales in libc](Locales-in-libc));
TRE's bracket parser adds the class as runs of consecutive characters.

Matching takes time linear in the subject for REs without
back-references; back-references are matched by backtracking.  The
parser changes TRE needs are in one local copy of `lib/tre-parse.c`
outside `dist/`, listed in `external/bsd/tre/README.aibsd`
([the import rule](Importing-upstream-projects#local-changes-glue-outside-dist)).

Whole matches are right, but TRE does not always report the
sub-match positions POSIX asks for, and `regex(3)` lists the cases
under BUGS: a subexpression need not take the longest string it can
within the match (`(a|ab)(c|bcd)(d*)` on `abcd` gives `a` for the first);
subexpressions inside a repetition that matched more than once with
different alternatives (`((..)|(.))*`) or inside a bounded repetition
of an optional atom (`X(.?){1,8}Y`); a back-reference to a
subexpression of a repetition, which can match where it should not
(`\(a\)*\1` matches the empty string at the start of `a`); and a
shortest repetition at the end of an RE, which can cut the whole match
short (`(a*)(a*?)` on `aaa`).  The tests mark each as an expected
failure with its reason.  [todo: a tagged-DFA matcher of aiBSD's own to replace TRE's
matcher; its design and tests once planned.]

## What POSIX leaves open, and the rule

POSIX.1-2024 leaves three kinds of things to the implementation:

- **implementation-defined** behaviour, which must be documented (for
  example whether `\+` in a basic RE is an operator);
- **undefined** constructs it names (a repetition operator after
  another one);
- constructs undefined because the grammar has no place for them (a
  repetition with nothing before it).

The rule applied here: **defined behaviour follows POSIX.1-2024; an
undefined construct gets a meaning only where implementations agree on
a useful one, and is an error otherwise.**  An error tells the writer
at once that the RE is not portable; a guessed meaning matches
something on one system and something else on the next.  What an
earlier engine happened to do with such a construct is no constraint.
`regex(3)` lists every choice under IMPLEMENTATION CHOICES, and
`re_format(7)` describes the grammar as implemented.

### Implementation-defined choices

- In a **basic RE**, `\+`, `\?` and `\|` are the extended RE operators
  `+`, `?` and `|`.  The standard allows either meaning; GNU and musl
  make them operators, FreeBSD's and OpenBSD's libc keep them as
  ordinary characters.  `\{1,\}` and `\{0,1\}` are the portable
  spellings of `\+` and `\?`, and there is no portable alternation in a
  basic RE.
- `^` and `$` at the start and end of a subexpression of a basic RE are
  anchors.
- `RE_DUP_MAX`, the largest count in a bound, is 255.
- A range whose end collates before its start (`[z-a]`) is
  `REG_ERANGE`.

### Undefined constructs that are errors

| Construct | Examples | Error |
|---|---|---|
| A repetition with nothing to repeat: at the start of an ERE or a subexpression, after `\|`; in a BRE a bound, `\+` or `\?` there | `*a`, `(*a)`, `a\|*b`, `{1}a`, BRE `\{1\}a`, `\+a` | `REG_BADRPT` |
| A repetition after another, except the `?` modifier of an ERE after a repetition | `a**`, `a{1}{2}`, `a*{2}`, `a*??`, BRE `a\{1\}*` | `REG_BADRPT` |
| A repetition of an anchor or word boundary (a parenthesised group may be repeated whatever it holds) | ERE `^*`, `a$+`, `\b*` | `REG_BADRPT` |
| A backslash before a letter with no meaning | `\q`, `\y` | `REG_EESCAPE` |
| A range that starts where another ends | `[a-m-o]` | `REG_ERANGE` |
| A `{` in an ERE that does not start a valid bound | `a{x`, `a{1` | `REG_BADBR`, `REG_EBRACE` |
| `(?` at the start of an ERE subexpression (TRE's extension syntax, undefined in POSIX) | `(?a)` | `REG_BADRPT` |

Two exceptions keep the standard's own definitions: in a basic RE a
`*` at the start of the RE or of a subexpression, or right after an
initial `^`, is an ordinary character (`**a` matches the text `**a`);
and `a*?` in an ERE is the shortest-match modifier, not a second
repetition.  Rejecting unknown letter escapes keeps those letters free
for escapes added later, as FreeBSD's libc does.

The checks sit in the parser's states (`external/bsd/tre/lib/tre-parse.c`):
`tre_at_dupl()` says whether the parser stands at a repetition operator
(in a BRE also at `\{`, `\+` and `\?`).  It is consulted where an atom
is expected (nothing to repeat) and right after a repetition has been
parsed (adjacent repetitions); `tre_is_assertion()` says whether the
operand about to be repeated is an anchor or word boundary that is not a
group.

### Undefined constructs that are extensions

These are accepted, as most implementations accept them:

- An empty alternative (`a||b`, `(a|)b`, `|a`), an empty RE and `()`
  match the empty string.
- A bound may leave out its minimum: `a{,3}` is `a{0,3}`.
- An unmatched `)` in an ERE is an ordinary character (`a)|b`), as in
  Spencer's engine and glibc; the required-literal search treats it the
  same way.
- A backslash before a character that is not a letter makes it
  ordinary (`\/`, `\-`).
- The GNU escapes listed under `REG_GNU` in `regex(3)` (`\w`, `\s`,
  `\b` and the rest) and the word bounds `[[:<:]]` and `[[:>:]]`
  are always recognised.

### How other implementations decide

| | aiBSD | FreeBSD libc | OpenBSD libc | FreeBSD libregex | glibc |
|---|---|---|---|---|---|
| BRE `\+`, `\?` | operators | ordinary | ordinary | operators | operators |
| Repetition at the start, `*a` (ERE) | error | error | error | error | error |
| Adjacent repetitions, `a**`, `a{1}{2}` | error | error | error | error | accepted |
| `^*` (ERE) | error | error | error | error | error |
| Empty alternative `a\|\|b` | empty match | error | error | empty match | empty match |
| Unknown letter escape `\q` | error | error | ordinary | error | ordinary |

FreeBSD's and OpenBSD's libc are Henry Spencer's engine, and so is
NetBSD's, which answers every row as FreeBSD's libc does; FreeBSD's
libregex is the same engine with GNU extensions turned on.  What
changes for programs moving from NetBSD is listed in
[Differences from NetBSD](Differences-from-NetBSD#regular-expressions).  Spencer's
engine also takes a `{` that no digit follows as an ordinary character;
here, in an ERE, it is an error.  Where the columns agree on a useful
meaning, it is kept; where they split, the stricter answer is the
portable one, since an RE that compiles everywhere means the same
everywhere only if no system guessed.

## Tests

`tests/lib/libc/regex/t_regex_posix2024.c` holds the cases for the rule:
`bre_operators` (the BRE operators, and that plain `+?|` stay ordinary),
`undefined_constructs` (each rejected form, the repeated group and the
BRE `*` that stay valid, and the empty alternatives),
`literal_prefilter` (matches that the required-literal search must not
lose, multibyte characters and `REG_STARTEND` included) and
`known_gaps`.  The inherited data-driven tests in
`tests/lib/libc/regex/data/` (`error.in`, `repet_*.in`, `meta.in`) carry
the same expectations in the old test format.

## Source pointers

`lib/libc/regex/regtre.c`, `lib/libc/regex/tre/`,
`lib/libc/regex/regex.3` (IMPLEMENTATION CHOICES),
`lib/libc/regex/re_format.7`, `external/bsd/tre/lib/tre-parse.c`,
`external/bsd/tre/README.aibsd`,
`tests/lib/libc/regex/t_regex_posix2024.c`.

## Further reading

- POSIX.1-2024, XBD chapter 9, Regular Expressions.
- Ville Laurikari, *Efficient submatch addressing for regular
  expressions* (master's thesis, Helsinki University of Technology,
  2001): the tagged automata TRE is built on.
