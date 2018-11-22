## General

General...

If the merging encounters an unrecoverable error, it terminates the program with `std::exit(EXIT_FAILURE)`.

See also: [[Direct construction|Construction Interface]]

### Insertion algorithm

The basic merging algorithm **extracts** the sequences from a compressed GBWT and **inserts** them into a dynamic GBWT. It is around **2 times slower** than direct construction. This algorithm is **single-threaded**.

### Fast algorithm

When the **node ids do not overlap** (e.g. the indexes are for different chromosomes), the record for a particular node will be identical in the merged GBWT and the source GBWT containing that node. We can then merge the GBWTs quickly by **interleaving** the records. This algorithm is **single-threaded**.

### Parallel algorithm

**Multi-threaded**.

## Merging tool

Existing indexes can be merged with `merge_gbwt`.

```
merge_gbwt [options] -o output input1 input2 [input3 ...]
```
The program reads `input1.gbwt`, **inserts the sequences** from `input2.gbwt` (and further inputs) to it, and writes the merged index to `output.gbwt`. For best performance, `input1` should be the **largest input**.

* `-o X`: Write the output to `X.gbwt`. Required.

**Example:** `merge_gbwt -o merged large small1 small2` inserts the sequences from `small1.gbwt` and `small2.gbwt` to `large.gbwt` and writes the merged index to `merged.gbwt`.

### Algorithm choice

* `-f`: Fast algorithm.
* `-i`: Insertion algorithm (default).
* `-p`: Parallel algorithm.

### Insertion algorithm

* `-b N`: Use batch size of `N` sequences. If the batch size is 0, all sequences are inserted as a single batch. Default: 2000.
* `-s N`: Use sample interval `N` in the inserted sequences. Set to 0 to sample only the end of each sequence. Default: 1024.

## Parallel algorithm

* `-C N`: Parallelize the search in chunks of `N` sequences per thread. Default: 1.
* `-M N`: Use `N` global merge buffers (merge 2^`N` thread buffers before writing to disk). Default: 6.
* `-P N`: Set the size of thread-specific (uncompressed) position buffers to `N` megabytes. Default: 64.
* `-S N`: Use `N` search threads. Default: number of logical CPU cores.
* `-t X`: Use directory `X` for temporary files. Default: `.`.
* `-T N`: Set the size of (compressed) thread buffer to `N` megabytes. Default: 256.

## Interface

### Insertion algorithm

This algorithm is used through a **member function** of `DynamicGBWT`.

```
void merge(const GBWT& source, size_type batch_size = MERGE_BATCH_SIZE, size_type sample_interval = SAMPLE_INTERVAL)
```

* `source`: Input GBWT.
* `batch_size`: Batch size in number of sequences. Use 0 to insert all sequences as a single batch. Default: 2000.
* `sample_interval`: Sample interval for the inserted sequences.

**Example:**

```
DynamicGBWT input1;
sdsl::load_from_file(input1, input1_name);
GBWT input2;
sdsl::load_from_file(input2, input2_name);
input1.insert(input2);
```

This reads the index from file `input1_name` as a dynamic GBWT `input1` and the index from file `input2_name` as a compressed GBWT `input2`. Then it inserts the sequences from `input2` into `input1`.

### Fast algorithm

The fast algorithm is a **constructor** of `GBWT`.

```
GBWT(const std::vector<GBWT>& sources)
```

* `sources`: Input GBWTs in the order the sequences will be inserted.

**Example:**

```
std::vector<GBWT> inputs(argc - 1);
for(int i = 1; i < argc; i++)
{
  std::string input_name = argv[i];
  sdsl::load_from_file(inputs[i - 1], input_name + GBWT::EXTENSION);
}
GBWT merged(inputs);
```

This reads the GBWT indexes for the base names specified in the command line arguments and merges them into a single index.

## References

Jouni Sirén: **Burrows-Wheeler transform for terabases**. Proc. DCC 2016, IEEE, pp. 211-220, Snowbird, Utah, USA, March 29 - April 1, 2016. DOI: [10.1109/DCC.2016.17](https://doi.org/10.1109/DCC.2016.17)
