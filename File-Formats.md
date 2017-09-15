**Everything here is subject to change.**

## Records

We split the BWT into **records**. Each record contains the part of the BWT corresponding to the reverse prefixes ending with a **node** of the graph. We do not have records for the **maximal range** *[1, offset]* of node identifiers not occurring in the collection. The record contains the following information:

* **Incoming edges** as pairs *(source node, path count)* in sorted order.
* **Outgoing edges** as pairs *(destination node, path rank)* in sorted order.
  * **Path rank** is the number of occurrences of the destination node in the records with identifier smaller than this record.
* **Run-length encoded BWT** as pairs *(edge rank, count)*.
  * **Edge rank** is the rank of the destination node in the list of outgoing edges.
* **Sampled identifiers** as pairs *(offset, identifier)*.
  * **Offset** is a lexicographic rank relative to the start of this record.
  * We currently sample one out of *1024* positions on each path.

## Dynamic FM-index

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

* `edge_type`, `run_type`, and `sample_type` are all pairs of 32-bit integers.

```
class DynamicGBWT
{
  GBWTHeader                 header;
  std::vector<DynamicRecord> bwt;
};
```

## Compressed index
