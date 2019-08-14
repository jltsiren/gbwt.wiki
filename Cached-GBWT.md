## General

The **cached GBWT** is a caching layer over the **compressed index**. It is defined in [cached_gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/cached_gbwt.h).

Caching is useful for workloads that **repeatedly access** the same subset of nodes. Accessed **records** are stored in an array and a hash table maps **node identifiers** to **cache offsets**. Future accesses are faster, because the header has already been decompressed and there is a pointer to the compressed body of the record.

**Warning:** The cache is **not thread-safe**. Use a separate cache for each query thread.

## Interface

```
class CachedGBWT
{
  const GBWT& index;
  mutable std::vector<edge_type>        cache_index;
  mutable std::vector<CompressedRecord> cached_records;
};
```

`CachedGBWT` supports the same [[query interface|Query Interface]] and [[search interface|Search Interface]] as `GBWT` and `DynamicGBWT`.

### 

