**Everything here is subject to change.**

## Records

We split the BWT into **records**. Each record contains the part of the BWT corresponding to the reverse prefixes ending with a **node** of the graph. We do not have records for the **maximal range** *[1, offset]* of node identifiers not occurring in the collection. The record contains the following information:

* **Incoming edges** as pairs *(source node, path count)* in sorted order.
* **Outgoing edges** as pairs *(destination node, path rank)* in sorted order.
  * **Path rank** is the number of occurrences of the destination node in the records with identifier smaller than this record.
* **Body** contains the run-length encoded BWT as pairs *(edge rank, count)*.
  * **Edge rank** is the rank of the destination node in the list of outgoing edges.
* **Sampled identifiers** as pairs *(offset, identifier)*.
  * **Offset** is a lexicographic rank relative to the start of this record.
  * We currently sample one out of *1024* positions on each path.

## Dynamic FM-index

The dynamic FM-index is used for **construction**.

```
struct GBWTHeader
{
  std::uint32_t tag;
  std::uint32_t version;
  std::uint64_t sequences;
  std::uint64_t size;
  std::uint64_t offset;
  std::uint64_t alphabet_size;
  std::uint64_t flags;
};
```

* Currently `tag` must be `0x6B376B37`, `version` must be `0`, and `flags` must be `0`.
* The index contains `sequences` sequences of total length `size`.
* `offset` defines the maximal range of node identifiers with no records.
* `alphabet_size` is the largest node identifier + 1.

```
struct DynamicRecord
{
  size_type                body_size;
  std::vector<edge_type>   incoming, outgoing;
  std::vector<run_type>    body;
  std::vector<sample_type> ids;
};
```

* `body_size` is the length of the BWT in this record.
* `edge_type`, `run_type`, and `sample_type` are all pairs of 32-bit integers.

```
class DynamicGBWT
{
  GBWTHeader                 header;
  std::vector<DynamicRecord> bwt;
};
```

## Compressed index

The compressed index is used for **queries** and **serialization**. It is roughly 10x smaller and 2x slower than the dynamic index. Each record is encoded as follows:

* **Incoming edges** are not stored. The information is recomputed when the dynamic index is loaded.
* **Outgoing edges** are encoded using `ByteCode`. The encoding starts with the outdegree, followed by the pairs of integers for each edge.
  * The **destination nodes** are differentially encoded.
  * In `ByteCode`, each byte contains the lowest remaining 7 bits of the integer, with the highest bit marking whether the encoding continues in the next node.
* **Body** is encoded using `Run`, which in turn uses `ByteCode`.
  * The first byte contains **edge rank** and an integer between *0* and *x = floor(256 / outdegree)*.
  * If the run length is less than *x*, it is encoded in the first byte as *run length - 1*.
  * Otherwise the first byte contains *x* and the following bytes encode *run length - x* using `ByteCode`.
  * If the local alphabet size (outdegree) is too large, we encode pair *(edge rank, run length - 1)* using `ByteCode`.

```
struct RecordArray
{
  size_type                        records;
  sdsl::sd_vector<>                index;
  sdsl::sd_vector<>::select_1_type select;
  std::vector<byte_type>           data;
};
```

* The array contains `records` records.
* `index` marks the start of each record with 1-bits, while `select` is used for finding the 1-bits.
* `data` is a byte array containing the encoding.


```
class GBWT
{
  GBWTHeader  header;
  RecordArray bwt;
  DASamples   da_samples;
};
```
