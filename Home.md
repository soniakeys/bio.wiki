# Bio
A bioinformatics package in Go.

Routines here were initially inspired by lessons from online bioinformatics courses.  The current purpose of the code is still simply for the author to explore bioinformatics in Go.  Yet, the collection of implemented algorithms is growing and so the purpose of this document is to provide organizing documentation beyond the godoc comments in the source.

## Source organization
One big package!  Perhaps it can be split along some logical lines in the future but for now everything is in package `bio`.

## Themes
The general theme is to use very simple types with the goal of performance.  (Material here copied from doc.go.)

### Sequence types
Byte slices, as []byte with no named type are used as the most general sequence type and a number of functions will operate on this type.  These functions will generally implement some string algorithm that is not specific to DNA or peptides.  These functions will generally treat []byte as a sequence of symbols and perform case sensitive symbol comparisons.

A number of types are defined as named types for byte slices and are intended to hold data restricted to some symbol set.  These are named with some indication of the expected symbol set and are documented with a list or description of the symbols.  Methods on the type will assume the symbol set.  For example the type DNA8 holds the eight symbols ACTGactg.

### Bit twiddling and base order
This library usually works with bases in the order ACTG and ACUG. In this order, bits 1 and 2 of the ASCII representations are 00, 01, 10, and 11, allowing indexes 0, 1, 2, 3 to be directly obtained from the ASCII. Yes, T and U are the same, 10.  In some cases this bit pattern is exploited for efficiency, in other cases this base order is maintained just for consistency within the library.
