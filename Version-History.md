## Current version

* New construction option: `GBWTBuilder` collects inserted sequences and builds GBWT in a background thread.
* Support for node and path orientations.

## Releases

### v0.2 (2017-10-20)

* The second pre-release.
* High-level interface (`find()`, `extend()`, `locate()`, `extract()`) shared between `GBWT` and `DynamicGBWT`.
* Construction from `std::vector<node_type>`, which is also the type of extracted sequences.
* More versatile construction program supporting multiple inputs and inserting sequences into an existing index.
* Tools display version information.

### v0.1 (2017-09-18)

* The first pre-release.
* Incremental index construction and GBWT merging.
* LF-mapping and `locate()` queries for determining path identifiers.

## Future work

* Construction of compressed/dynamic GBWT from the other.
* Special case for merging when the node ids do not overlap.
* Encode the destination of the first outgoing edge relative to the current node.
* Construction parameters: sample interval, verbosity level.
* Incremental construction without buffering: Make the `Sequence` objects public and extend each sequence by one node at a time.
  * This only works with forward orientation.
* Memory-mapped compressed GBWT.
