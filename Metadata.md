## General

**Metadata** is optional information associated with **path identifiers**. Each path can have a **name** that consists of four components: **sample identifier**, **contig identifier**, **phase number**, and a running **count** for the same sample/contig/phase combination. Each sample and contig may also have a **unique** string as its **name**.

### Data model

* **Samples** and **contigs** are **semantically meaningful** fields. Selecting paths by sample or contig should yield meaningful results.
* **Contigs** should correspond to **non-overlapping** objects such as reference contigs/paths or graph components.
* **Phase number** can be used for differentiating **fully overlapping** paths for the same sample and contig. The field is typically used for haplotypes in diploid/polyploid samples.
* **Haplotype count** should be equal to the number of distinct **(sample, phase) pairs**.
* The **count** field can be used for **non-overlapping** or **potentially overlapping** paths with the same sample and contig.
* If there are multiple **phase numbers** in use, selecting paths by **sample**, **contig**, and **phase** should yield meaningful results. For example, this could retrieve path fragments that can be ordered by the count field.

### Version history

|Metadata format version|GBWT version|Changes|
|:---------------------:|:----------:|:------|
|2                      |v1.3        |Serialization using simple-sds data structures. Compatible with versions 0 to 1.|
|1                      |v0.9        |Path/sample/contig names. Compatible with version 0.|
|0                      |v0.7        | |

## Technical information

### Samples, haplotypes, and contigs

The **header** contains summary statistics about the paths: the number of **samples**, **haplotypes**, and **contigs**. Valid sample identifiers are `0` to `sample_count - 1`, while the valid contig identifiers are `0` to `contig_count - 1`. The number of haplotypes represents the total number of start-to-end paths embedded in the graph.

### Index construction

The `build_gbwt` tool automatically creates metadata when the index is built from a **VCF parse** (see [[Haplotype Generation]]). Each **input file** is assumed to represent a different **contig**. When loading an **existing index**, metadata is only written if the index already contains it. In this case, the tool assumes that we are inserting **new contigs** for the same samples.

### Metadata merging

**Merging** GBWT indexes (see [[GBWT Merging|GBWT Merging]]) also merges the metadata, if both indexes contain it. Otherwise the merged index will not have any metadata. There are three merging approaches:

* **Merge by names:** If both indexes contain sample/contig names, the names from the **input index** that do not exist in the **current index** are appended to names in the **current index**.
* **New samples/contigs:** The samples/contigs from the **input index** are appended to the names in the **current index**.
* **Same samples/contigs:** Both indexes are assumed to contain the same samples/contigs. If one of them contains names, they will be used in the merged index.

By default, samples and contigs will be **merged by names**. Otherwise the **insertion algorithm** and the **parallel algorithm** will assume new samples for the same contigs, while the **fast algorithm** will assume new contigs for the same samples. In any case, **path names** from the **input index** will be appended to the names in the **current index**.

Merging also updates the **haplotype count**. If the samples are **merged by name** and the index contains **path names**, the number of haplotypes will be counted from the path names. If there are no path names, the new number of haplotypes will be **estimated** from the old sample and haplotype counts. When merging indexes with **same samples**, the haplotype count remains unchanged. When there are **new samples** the new haplotype count is the sum of the old counts.

## Data formats

See also [[File Formats|File Formats]].

### Path names

```
struct PathName
{
  path_name_type sample;
  path_name_type contig;
  path_name_type phase;
  path_name_type count;
};
```

A **path name** is a combination of **sample identifier**, **contig identifier**, **phase number**, and **running count**. Type `path_name_type` is either `short_type` or `size_type`, depending on whether `GBWT_SAVE_MEMORY` has been defined (see [[Data Types]]). Each sample/phase combination represents a **haplotype**.

### Dictionaries

```
class Dictionary
{
  sdsl::int_vector<0> offsets;
  sdsl::int_vector<0> sorted_ids;
  std::vector<char> data;
};
```

A **dictionary** stores the mapping between **names** and **identifiers**. The names are concatenated in `data`, and the name with identifier `i` is stored between iterators `data.begin() + offsets[i]` and `data.begin() + offsets[i + 1]`. Array `sorted_ids` stores the identifiers in the **lexicographic order** of names.

### Metadata record

```
class Metadata
{
  std::uint32_t tag;
  std::uint32_t version;
  std::uint64_t sample_count;
  std::uint64_t haplotype_count;
  std::uint64_t contig_count;
  std::uint64_t flags;

  std::vector<PathName> path_names;
  Dictionary            sample_names;
  Dictionary            contig_names;
};
```

* Currently `tag` must be `0x6B375E7A` and `version` must be `1`.
* The following flags are stored in the bitfield `flags`:
  * `FLAG_PATH_NAMES = 0x0001`: The metadata contains path names.
  * `FLAG_SAMPLE_NAMES = 0x0002`: The metadata contains sample names.
  * `FLAG_CONTIG_NAMES = 0x0004`: The metadata contains contig names.
* There are there are `sample_count` samples with `haplotype_count` haplotypes over `contig_count` contigs.
* `path_names`, `sample_names`, and `contig_names` contain the corresponding names.

## Interface

Both `GBWT` and `DynamicGBWT` implement the following metadata interface:

* `bool hasMetadata() const`: Does the index **contain** metadata?
* `void addMetadata()`: **Adds** a metadata record to the index.
* `void clearMetadata()`: **Removes** all metadata from the index.
* `Metadata metadata`: The **metadata record**.

The metadata record itself has an interface defined in [metadata.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/metadata.h) as `class Metadata`.

### Basic statistics

* `size_type samples() const`: **Number of samples** in the index.
* `size_type haplotypes() const`: **Number of haplotypes** in the index.
* `size_type contigs() const`: **Number of contigs** in the graph.
* `void setSamples(size_type n)`: Set the number of samples to `n`.
* `void setHaplotypes(size_type n)`: Set the number of haplotypes to `n`.
* `void setContigs(size_type n)`: Set the number of contigs to `n`.

### Path names

* `bool hasPathNames() const`: Does the metadata contain **path names**?
* `size_type paths() const`: **Number of paths** in the metadata.
* `const PathName& path(size_type i) const`: **Name** of the path with identifier `i`.
* `std::vector<size_type> findPaths(size_type sample_id, size_type contig_id) const`: Sorted list of **path identifiers** for sample `sample_id` and contig `contig_id`.
* `std::vector<size_type> pathsForSample(size_type sample_id) const`: Sorted list of **path identifiers** for sample `sample_id`.
* `std::vector<size_type> pathsForContig(size_type contig_id) const`: Sorted list of **path identifiers** for contig `contig_id`.
* `void addPath(const PathName& path)`: **Append** a new path name.
* `void addPath(size_type sample, size_type contig, size_type phase, size_type count)`: **Append** a new path name.
* `void clearPathNames()`: **Remove** path names from the metadata.

In a **bidirectional index**, metadata **path identifier** `i` corresponds to GBWT path identifiers `Path::encode(i, false)` and `Path::encode(i, true)`.

### Sample names

* `bool hasSampleNames() const`: Does the metadata contain **sample names**?
* `std::string sample(size_type i)`: **Name** of the sample with identifier `i`, or an empty string if there is no such sample.
* `size_type sample(const std::string& name) const`: **Identifier** of the sample with name `name`, or `samples()` if there is no such sample.
* `void setSamples(const std::vector<std::string>& names)`: Use the provided list of strings as **sample names** and update sample count accordingly.
* `void addSamples(const std::vector<std::string>& names)`: **Append** the provided list of strings to the current **sample names** and update sample count accordingly.
* `void clearSampleNames()`: **Remove** sample names from the metadata.

### Contig names

* `bool hasContigNames() const`: Does the metadata contain **contig names**?
* `std::string contig(size_type i)`: **Name** of the contig with identifier `i`, or an empty string if there is no such contig.
* `size_type contig(const std::string& name) const`: **Identifier** of the contig with name `name`, or `contigs()` if there is no such contig.
* `void setContigs(const std::vector<std::string>& names)`: Use the provided list of strings as **contig names** and update contig count accordingly.
* `void addContigs(const std::vector<std::string>& names)`: **Append** the provided list of strings to the current **contig names** and update contig count accordingly.
* `void clearContigNames()`: **Remove** contig names from the metadata.

### Remove metadata

* `std::vector<size_type> removeSample(size_type sample_id)`: Removes all metadata for **sample identifier** `sample_id`. Returns the list of removed **path identifiers**.
* `std::vector<size_type> removeContig(size_type contig_id)`: Removes all metadata for **contig identifier** `contig_id`. Returns the list of removed **path identifiers**.

When a sample / contig is removed, old sample / contig / path ids may be invalidated. Hence samples and contigs should be removed **one at a time**:

```
void removeSamples(DynamicGBWT& index, const std::vector<std::string>& sample_names)
{
  for(const std::string& name : sample_names)
  {
    size_type sample_id = index.metadata.sample(name);
    std::vector<size_type> paths = index.metadata.removeSample(sample_id);
    index.remove(paths);
  }
}
```

## Metadata tool

The `metadata_tool` tool can be used to view and remove metadata. By default, the tool prints the **basic metadata**.

```
metadata_tool [options] basename
```

* `-s`: Print all sample names.
* `-c`: Print all contig names.
* `-p`: Print all path names.
* `-t`: Print all tags.
* `-r`: Remove all metadata and overwrite the original index.
