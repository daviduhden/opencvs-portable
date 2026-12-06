# Distributed date parser

`date.c` is the Berkeley byacc output from `src/date.y`. It was
regenerated with the Ubuntu 26.04 package `byacc=1:2.0.20241231-1build1`.
The package SHA-256 is
`de84c798fd771d99a530c8fb1069f79fb467926063127947ab92fb5cea42d1e3`.
`GENERATOR.txt` records the generator version, package, command and grammar
SHA-256. The portability inventory records the generated file's SHA-256.

The generated file retains the notices copied from the grammar, including
the ISC notice for portability changes. Berkeley yacc's parser skeleton
is public domain. Users build the checked-in parser without a generator.

The manual CI parser job regenerates in a temporary directory, uploads
`generated-date-parser` and compares it with the checked-in files. After
a grammar change, retrieve the artifact even if the comparison fails.
Review and incorporate both files together with the provenance hash before
requesting verification of the new revision.

## Date expression semantics

`date_parse` in `src/date.y` parses user-supplied dates and revision
selectors. Missing calendar fields default to the current local date.
The clock fields default to midnight and the time zone defaults to local
time. A relative-only expression starts from the current instant.
The parser applies relative seconds, then calendar months, then a weekday
adjustment when there was no explicit date.
It uses shared parser state for the current expression, so calls must be
serialized. Callers treat a return value of `(time_t)-1` as an error.

The Entries and Tag readers in `src/entries.c` use a separate fixed UTC
timestamp format for on-disk sticky dates.
