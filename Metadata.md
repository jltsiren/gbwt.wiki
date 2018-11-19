## General

Starting from v0.7, a GBWT index can store optional **metadata**. At the moment, the metadata is limited to a few numerical values:

* The number of **samples** in the index.
* The number of **haplotypes** in the index.
* The number of **contigs** in the graph.

Metadata can be set by using the `metadata` tool. There is no **interface** for setting the metadata, though one can change the metadata fields directly.

The metadata is updated when two or more indexes are **merged**. If one of the indexes is missing metadata, the merged index will not have metadata either. **Inserting** new sequences into the index does not update the metadata.

## Interface

Both `GBWT` and `DynamicGBWT` implement the metadata interface.

## Metadata tool
