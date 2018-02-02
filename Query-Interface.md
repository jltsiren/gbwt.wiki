## General

All queries use a **single thread**. Unless otherwise noted, they are member functions of `GBWT` and `DynamicGBWT`. The structures are defined in [gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/gbwt.h) and [dynamic_gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/dynamic_gbwt.h), respectively.

## Data types and utility methods

These are defined in [utils.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/utils.h), unless otherwise noted.

### Integer types

```
typedef std::uint64_t size_type;
typedef std::uint32_t short_type;
typedef std::uint8_t  byte_type;
```

The interface uses several aliases for `size_type`:

* `node_type`: **Node identifier**.
* `comp_type`: **Record identifier**, compacted node identifier.
* `rank_type`: **Edge rank**, a character in the local alphabet of a record.

Plain `size_type` is used for **path identifiers** and **record offsets**.

### Ranges

```
typedef std::pair<size_type, size_type> range_type;
```

**Closed ranges** are represented as pairs of integers. If `rng` is a range, it denotes the integers from `rng.first` to `rng.second` (inclusive). If `rng.first + 1 > rng.second + 1`, the range is **empty**. This means that `range_type(0, -1)` is empty, even though the integers are unsigned.

`struct Range` defines a number of static functions:

* `size length(range_type range)`: The **length** of `range`.
* `bool empty(range_type range)`: Is `range` **empty**?
* `size_type bound(size_type value, range_type range)`: **Adjusts** `value` up or down until it falls within `range`. If `range` is empty, returns `range.first`.
* `size_type bound(size_type value, size_type low, size_type high)`: As above with `range_type(low, high)` as `range`.
* `range_type empty_range()`: Returns the **empty range** `range_type(1, 0)`.

### Integer pairs

The following types use 32-bit integers to **reduce the size** of the dynamic GBWT: 

```
typedef std::pair<short_type, short_type> edge_type;
typedef std::pair<short_type, short_type> run_type;
typedef std::pair<short_type, short_type> sample_type;
```

Their intended semantics are the following:

```
typedef std::pair<node_type, size_type> edge_type;
typedef std::pair<rank_type, size_type> run_type;
typedef std::pair<size_type, size_type> sample_type;
```

* `edge_type`: Node identifier and record offset.
* `run_type`: Edge rank and run length.
* `sample_type`: Record offset and path identifier.

### Search state

Many **high-level queries** use search states, which represent a range of record offsets in a node. The state is defined in [algorithms.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/algorithms.h).

```
struct SearchState
{
  node_type  node;
  range_type range;

  size_type size() const;
  bool empty() const;
};
```

* `node`: Node identifier.
* `range`: Range of record offsets.
* `size_type size() const`: The same as `Range::length(range)`.
* `bool empty() const`: The same as `Range::empty(range)`.

## High-level interface

The high-level queries check that the query parameters are **valid**.

### Searching

These queries return a **search state**, which is empty if the parameters are invalid. A pattern **matches** a search state, if the **prefixes** in the range of record offsets **end** with the pattern. The iterators are assumed to be **input iterators**.

```
SearchState find(node_type node) const
template<class Iterator> SearchState find(Iterator begin, Iterator end) const
```

This query returns the **search state** matching the **pattern**.

* `node`: Node identifier.
* `begin`: **Start** of the pattern, inclusive.
* `end`: **End** of the pattern, exclusive.

```
SearchState prefix(node_type node) const
template<class Iterator> SearchState prefix(Iterator begin, Iterator end) const
```

These queries return the **search state** for the prefixes of the indexed paths that are **equal to the pattern**.

* `node`: Node identifier.
* `begin`: Start of the pattern, inclusive.
* `end`: End of the pattern, exclusive.

```
SearchState extend(SearchState state, node_type node) const
template<class Iterator> SearchState extend(SearchState state, Iterator begin, Iterator end) const
```

These queries **extend the search** from the given **search state**. `extend(find(A), B)` is equivalent to searching for the **concatenation** with `find(A + B)`.

* `state`: Search state where the search is started.
* `node`: Node identifier.
* `begin`: Start of the pattern, inclusive.
* `end`: End of the pattern, exclusive.

### Path identifiers

These convert **positions** to **path identifiers**. On the average, it takes *d/2* steps of `LF()` to find a sampled identifier, where *d* is the sample interval.

```
size_type locate(node_type node, size_type i) const
size_type locate(edge_type position) const
```

This query returns the **path identifier** for the given position. It **iterates** `LF()` until it finds a sample. If the position is invalid, the return value is `invalid_sequence()`.

* `node`: Node identifier.
* `i`: Record offset.
* `position`: A combination of the above.

```
std::vector<size_type> locate(node_type node, range_type range) const
std::vector<size_type> locate(SearchState state) const
```

This query returns the **set of path identifiers** for the given range of positions. It is much **faster** than calling `locate()` separately for each record offset. If the range of positions is invalid, the returned set will be empty.

* `node`: Node identifier.
* `range`: Range of record offsets.
* `state`: A combination of the above.

### Extracting paths

```
std::vector<node_type> extract(size_type sequence) const
```

This query returns the **path** with **path identifier** `sequence`. If the identifier is invalid, the returned path is **empty**.

* `sequence`: Path identifier.

## Low-level interface

The low-level interface assumes that the parameter values are **valid**. The validity can be checked with `contains()`.

### Index statistics

Most of these are **fast inline functions**.

* `size_type size() const`: **Total length** of the paths.
* `bool empty() const`: Is the index **empty**?
* `size_type sequences() const`: **Number of paths** (sequences) in the index.
* `size_type sigma() const`: **Alphabet size**; largest node identifier + 1.
* `size_type effective() const`: **Effective alphabet size**; largest record identifier + 1.
* `size_type runs() const`: **Number of runs** in the BWT. Expensive.
* `size_type samples() const`: **Number of sampled path identifiers** in the index. Expensive in `DynamicGBWT`.

### Nodes

* `bool contains(node_type node) const`: Is there **a record** for node `node`; is `node` in the effective alphabet?
* `bool contains(edge_type position) const`: As above, but also checks that the **record offset** is valid.
* `bool contains(SearchState state) const`: As above, but also checks that the **range of record offsets** is non-empty and valid.
* `bool hasEdge(node_type from, node_type to) const`: Is there **an edge** from node `from` to node `to`.
* `std::vector<edge_type> edges(node_type from) const`: Returns the edges from node `from`.
* `comp_type toComp(node_type node) const`: **Record identifier** for node `node`.
* `node_type toNode(comp_type comp) const`: **Node identifier** for record `comp`.
* `size_type nodeSize(node_type node) const`: **Record size** for node `node`; the number of occurrences of `node` in the BWT. Relatively expensive in `GBWT`.

### Navigation and searching

These operations are based on **positions** expressed as a combination of a **node identifier** and a **record offset**. They return either positions or offsets. Errors are expressed with `invalid_edge()`, `invalid_offset()`, or `Range::empty_range()`.

* `edge_type LF(node_type from, size_type i) const`: Move from node `from` offset `i` to the **next node** on the path.
* `edge_type LF(edge_type position) const`: As above.
* `size_type LF(node_type from, size_type i, node_type to) const`: Start from node `from` offset `i` and get the **next offset**, assuming that the next node is `to`.
* `size_type LF(edge_type position, node_type to) const`: As above.
* `range_type LF(node_type from, range_type range, node_type to) const`: Start from range `range` of offsets in node `from` and get the **range of successors** in node `to`.
* `range_type LF(SearchState state, node_type to) const`: As above.

### Sequences

These queries convert between **positions** and **path identifiers**. Errors are expressed with `invalid_edge()` and `invalid_sequence()`.

* `edge_type start(size_type sequence) const`: The **position** for the start of path `sequence`.
* `size_type tryLocate(node_type node, size_type i) const`: The sampled **path identifier** at node `node`, record offset `i` or `invalid_sequence()` if there is no sample.
* `size_type tryLocate(edge_type position) const`: As above.
