## Other ideas

There are many ideas that could improve the GBWT, at least in principle. This page documents some of them and discusses their benefits and obstacles to implementation.

## Bidirectional endmarker

The BWT in the endmarker record stores the first node on each path. When the GBWT is bidirectional, each path is followed by its reverse complement. Hence the BWT in the endmarker usually consists of an alternating sequence of (small node id, forward), (large node id, reverse) pairs. Naive run-length encoding does not work with such sequences, but it would be easy to adapt it to encode runs of pairs. This could be useful if there are many paths in the GBWT.
