## General

GBWT is built by inserting sequences in **batches** to a dynamic FM-index (`DynamicGBWT`). The construction algorithm is based on BCR and RopeBWT2. A single step of the algorithm consists of **extending** each sequence in the current batch by one node.

**Batch size** provides a time/space trade-off. Large batches require more **memory**, as the sequences must be loaded into memory. On the other hand, if the sequences are **aligned** (to some extent), the number of **records** modified in each step remains small, and the algorithm is faster.

Each batch must consist of **entire sequences**. If batch size is specified in number of nodes and the last sequence is not fully contained in the batch, the actual batch size will be **smaller than specified**.

The construction is **partially multi-threaded**. There is little benefit in using more than 2 or 4 threads, however. Index verification can take advantage of tens of threads.

See [the data model|Data Model] for input specifications.

## Construction programs

### Construction

The main construction program is `build_gbwt`.

```
build_gbwt [options] base_name
```

* The program reads input from `base_name` and writes the index to `base_name.gbwt`.
* `-b N`: Insert the sequences in batches of `N` million nodes. Use batch size 0 to insert all sequences in a single batch. Default: 100.
* `-v`: Verify the correctness of the index with various queries based on the input.

**Example:** `build_gbwt -b 200 input` reads the sequences from `input`, builds the GBWT in batches of 200 million nodes, and writes the index to `input.gbwt`.

### Merging

Existing indexes can be merged with `merge_gbwt`.

```
merge_gbwt [options] input1 [input2 ...] output
```

* The program reads `input1.gbwt`, inserts the sequences from `input2.gbwt` (and further inputs) to it, and writes the merged index to `output.gbwt`.
* For best performance, `input1` should be the largest input.
* `-b N`: Use batch size of `N` sequences. Default: 2000.

**Example:** `merge_gbwt large small1 small2 merged` inserts the sequences from `small1.gbwt` and `small2.gbwt` to `large.gbwt` and writes the merged index to `merged.gbwt`.

## Global settings

The construction writes **status information** to `stderr`. There are four possible **verbosity levels**, which can be set using `Verbosity::set(size_type new_level)`:

|Level                |Numerical|Description|
|---------------------|:-------:|-----------|
|`Verbosity::SILENT`  |        0|No status information|
|`Verbosity::BASIC`   |        1|Basic progress information and statistics on the input and the final index|
|`Verbosity::EXTENDED`|        2|Adds intermediate statistics for each batch|
|`Verbosity::FULL`    |        3|Adds detailed information for each batch (default)|

## GBWT construction

`DynamicGBWT` is defined in [dynamic_gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/dynamic_gbwt.h).

GBWT construction is based on creating an empty index with the **default constructor** `DynamicGBWT()` and then **inserting** sequences into it with one or more `DynamicGBWT::insert()` calls.

### Single batch

If you can generate the sequences **incrementally**, this options allows building the GBWT without storing the sequences explicitly.

```
void insert(const text_type& text);
```

* `text`: a batch of sequences.

**Example:**

```
DynamicGBWT gbwt;
for(size_type i = 0; i < source.size(); i += 1000)
{
  sdsl::int_vector<0> batch = source.get(i, std::min(i + 1000, source.size()) - 1);
  gbwt.insert(batch);
}
```

This builds GBWT for `source`, generating batches of 1000 sequences and inserting them into an initially empty index.

## Serialization

## References

Markus J. Bauer, Anthony J. Cox, and Giovanna Rosone: **Lightweight algorithms for constructing and inverting the BWT of string collections**.
Theoretical Computer Science 483:134–148, 2013.
[DOI: 10.1016/j.tcs.2012.02.002](https://doi.org/10.1016/j.tcs.2012.02.002)

Heng Li: **Fast construction of FM-index for long sequence reads**.
Bioinformatics 30(22):3274–3275, 2014.
[DOI: 10.1093/bioinformatics/btu541](https://doi.org/10.1093/bioinformatics/btu541)
