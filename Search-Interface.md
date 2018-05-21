## General

All queries use a **single thread**. They check that the query parameters are **valid**. The following functions are member functions of `GBWT` and `DynamicGBWT`. The structures are defined in [gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/gbwt.h) and [dynamic_gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/dynamic_gbwt.h), respectively.

## Searching

These queries return a **search state**, which is empty if the parameters are invalid. A pattern **matches** a search state, if the **prefixes** in the range of record offsets **end** with the pattern. The iterators are assumed to be **input iterators**.

### Paths containing a pattern

```
SearchState find(node_type node) const
template<class Iterator> SearchState find(Iterator begin, Iterator end) const
```

This query returns the **search state** matching the **pattern**.

* `node`: Node identifier.
* `begin`: **Start** of the pattern, inclusive.
* `end`: **End** of the pattern, exclusive.

### Paths starting with a pattern

```
SearchState prefix(node_type node) const
template<class Iterator> SearchState prefix(Iterator begin, Iterator end) const
```

These queries return the **search state** for the prefixes of the indexed paths that are **equal to the pattern**.

* `node`: Node identifier.
* `begin`: Start of the pattern, inclusive.
* `end`: End of the pattern, exclusive.

### Extending the search

```
SearchState extend(SearchState state, node_type node) const
template<class Iterator> SearchState extend(SearchState state, Iterator begin, Iterator end) const
```

These queries **extend the search** from the given **search state**. `extend(find(A), B)` is equivalent to searching for the **concatenation** with `find(A + B)`.

* `state`: Search state where the search is started.
* `node`: Node identifier.
* `begin`: Start of the pattern, inclusive.
* `end`: End of the pattern, exclusive.

## Determining the matching paths

These convert **positions** to **path identifiers**. On the average, it takes *d/2* steps of `LF()` to find a sampled identifier, where *d* is the sample interval.

### Single positions

```
size_type locate(node_type node, size_type i) const
size_type locate(edge_type position) const
```

This query returns the **path identifier** for the given position. It **iterates** `LF()` until it finds a sample. If the position is invalid, the return value is `invalid_sequence()`.

* `node`: Node identifier.
* `i`: Record offset.
* `position`: A combination of the above.

### Ranges of positions

```
std::vector<size_type> locate(node_type node, range_type range) const
std::vector<size_type> locate(SearchState state) const
```

This query returns the **set of path identifiers** for the given range of positions. It is much **faster** than calling `locate()` separately for each record offset. If the range of positions is invalid, the returned set will be empty.

* `node`: Node identifier.
* `range`: Range of record offsets.
* `state`: A combination of the above.

## Extracting paths

```
std::vector<node_type> extract(size_type sequence) const
```

This query returns the **path** with **path identifier** `sequence`. If the identifier is invalid, the returned path is **empty**.

* `sequence`: Path identifier.
