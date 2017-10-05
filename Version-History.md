## Current version

* High-level interface (`find()`, `extend()`, `locate()`, `extract()`) shared between `GBWT` and `DynamicGBWT`.
* Construction from `std::vector<node_type>`, which is also the type of extracted sequences.
* More versatile construction program supporting multiple inputs and inserting sequences into an existing index.

## Releases

### v0.1 (2017-09-18)

* The first pre-release.
* Incremental index construction and GBWT merging.
* LF-mapping and `locate()` queries for determining path identifiers.

## Future work

* Construction of compressed/dynamic GBWT from the other.
* Special case for merging when the node ids do not overlap.
* Encode the destination of the first outgoing edge relative to the current node.
* Construction parameters: sample interval, verbosity level.
* Construction program: insert sequences to an existing index.
* Memory-mapped compressed GBWT.
