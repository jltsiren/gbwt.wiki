## General

GBWT is built by inserting sequences in **batches** to a dynamic FM-index (`DynamicGBWT`). The construction algorithm is based on BCR and RopeBWT2. A single step of the algorithm consists of **extending** each sequence in the current batch by one node.

**Batch size** provides a time/space trade-off. Large batches require more **memory**, as the sequences must be loaded into memory. On the other hand, if the sequences are **aligned** (to some extent), the number of **records** modified in each step remains small, and the algorithm is faster.

See [the data model|Data Model] for input specifications.

## Construction programs

## Global settings

The construction writes **status information** to `stderr`. There are four possible **verbosity levels**, which can be set using `Verbosity::set(size_type new_level)`:

|Level                |Numerical|Description|
|---------------------|:-------:|-----------|
|`Verbosity::SILENT`  |        0|No status information|
|`Verbosity::BASIC`   |        1|Basic progress information and statistics on the input and the final index|
|`Verbosity::EXTENDED`|        2|Adds intermediate statistics for each batch|
|`Verbosity::FULL`    |        3|Adds detailed information for each batch (default)|

## GBWT construction

## References

Markus J. Bauer, Anthony J. Cox, and Giovanna Rosone: **Lightweight algorithms for constructing and inverting the BWT of string collections**.
Theoretical Computer Science 483:134–148, 2013.
[DOI: 10.1016/j.tcs.2012.02.002](https://doi.org/10.1016/j.tcs.2012.02.002)

Heng Li: **Fast construction of FM-index for long sequence reads**.
Bioinformatics 30(22):3274–3275, 2014.
[DOI: 10.1093/bioinformatics/btu541](https://doi.org/10.1093/bioinformatics/btu541)
