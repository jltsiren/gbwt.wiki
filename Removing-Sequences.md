## General

**Removing** sequences from GBWT is similar to **inserting** them. The implemented algorithm is an **in-memory** variant of the parallel merging algorithm. Multiple **search threads** search for the sequences to be removed, building the **rank array** in memory. The **positions** specified by the rank array are then removed from the index. Because the **uncompressed** rank array is stored in memory, requiring temporarily up to tens of bytes times the total length of the sequences, the algorithm is mostly suited for removing a small number of sequences.

## Remove tool

## Interface
