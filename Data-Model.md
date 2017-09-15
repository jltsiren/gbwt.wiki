# Introduction

GBWT is a **substring index** for collections of **similar paths** in a graph. It is implemented as a **multi-string BWT** of the (reverse) node sequences.

# Assumptions

# Input format

# Queries

As an FM-index, GBWT supports many kinds of queries. The following have been implemented so far:

* **Extract** a path, given its **identifier**.
* Find the **lexicographic range** of subpaths matching the **pattern string**.
* Determine the **identifier** of a path, given the **lexicographic rank** of a reverse prefix.

# References

Richard Durbin: **Efficient haplotype matching and storage using the Positional Burrows-Wheeler Transform (PBWT)**.
Bioinformatics 30(9):1266-1272, 2014.
DOI: [10.1093/bioinformatics/btu014](https://doi.org/10.1093/bioinformatics/btu014)

Adam M. Novak, Erik Garrison, and Benedict Paten: **A graph extension of the positional Burrows-Wheeler transform and its applications**.
Algorithms for Molecular Biology 12:18, 2017.
DOI: [10.1186/s13015-017-0109-9](https://doi.org/10.1186/s13015-017-0109-9)
