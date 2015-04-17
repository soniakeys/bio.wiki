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

# Functionality
Godoc's alphabetical presentation is a little messy for this package.  Here are some topic groupings.  Only the tersest descriptions are given here; see the godoc for full documentation.

## Basic sequence operations
Sequence types defined simply as `[]byte` are `Seq`, `DNA`, `DNA8`, `RNA`, `RNA8`, `AA`, `AA20`.  These types have no constructor functions; simply use a type conversion from `[]byte` or `string`.  They all have stringers which are simple string type conversions.  Also a number of functions work directly on string values.

As a term, a `kmer` is a sequence of a certain number (k) bytes.  There is no separate type defined for a single kmer value but the list type `Kmers []DNA8` carries the assumption that all list elements are the same length.  In contrast elements of `DNA8List []DNA8` may or may not be all the same length, depending on context.

### Simple transformations
* ASCII case conversion: `Seq.ToLower`, `Seq.ToUpper`,
* DNA to RNA: `DNA.Transcribe`, `DNA8.Transcribe`
* Complement, reverse complement: `DNA8Complement`, `DNA8.ReverseComplement`
* With IUPAC ambiguity: `DNAComplement`, `DNA.ReverseComplement`

## Simple tests and statistics
* Hamming distance: `Seq.Hamming`, `DNA8.Hamming`
* Symbol counts: `Seq.Freq`, `Seq.FreqMap`, `DNA.BaseFreq`, `DNA8.BaseFreq`, `RNA8.BaseFreq`, `DNA.GCContent`, `DNA8.GCContent`
* Search statistics: `Seq.AllCount`
* `GCSkew`, `TiTvRatio(DNA)`, `TiTvRatio(DNA8)`
* Data validation: `Kmers.Uniform`

## Combinatorial
`KmerComposition(string)`, `DNA8.HammingVariants`, `DNA8.Inc`

## Sequence assembly

## Sequence searching
* Linear search: `Seq.AllIndex`, `Seq.AllCount`, `Seq.HammingAllIndex`
* Search reading frames: `DNA8.AAFindAllIndex`, `DNA8.AAFindAllIndex3RC`
* Find most frequent: `ModalKmers(string)`, `DNA8.ModalHammingKmers`, `DNA8.ModalHammingKmersRC`
* Find clustered repeats: `KmerClumps(string)`
* Find best match: `Seq.KmersNearestMotif`, `DNA8.KmersNearestMotif`
* Distance of best match `DNA8.MotifHamming`, `DNA8List.MotifHamming`
* Replication origin: `MinGCSkew`
* Find complement-palindromes: `DNA8.PalFindAllIndex`
* Find motifs common to each sequence in a list: `DNA8List.HammingMotifs`, `DNA8List.MedianMotifs`, `DNA8List.GreedyMotifSearch`, `DNA8List.RandomMotifSearch`, `DNA8List.GibbsMotifSearch`

## Profile and consensus
A `CountProfile` object holds integer counts, a `FracProfile` normalizes these to float64 values <= 1.0.
* `DNAConsensus([]DNA)` computes consensus and "match" score directly from strings without constructing profile
* `Kmers.Consensus` as above, but for DNA8
* `Kmers.ConsensusHamming` computes cumulative hamming distance ("mismatch") directly from kmers without constructing profile
* `Kmers.Entropy` computes Entropy -- "mismatch" sense like hamming but better
* `Kmers.EntropyContributions` individual entropy terms

* `Kmers.CountProfile`, `CountProfile.Add` construct a profile
* `CountProfile.Consensus` returns DNA consensus and "match" score
* `Kmers.FracProfile`, `Kmers.LaplaceProfile` construct
* `FracProfile.Entropy`, `FracProfile.CrossEntropy`, `FracProfile.RelativeEntropy`
* `FracProfile.KmerProbability` compute probability of a given kmer
* `FracProfile.MostProbKmer`, FracProfile.MostProbKmers`  construct the most probable kmers

## Sequence alignment

## Protein mass spectrometry

## Evolution

## Quirky half-baked stuff, maybe should be removed
* Delete sub-sequences: `Splice(string)`
* DeBruijn stuff: `Adjacency`, `Overlap`, `DeBruijn`, `DeBruijnK`
