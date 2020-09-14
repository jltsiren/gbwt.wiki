## General

The **r-index** is a fast `locate()` structure that can be used to augment the **compressed GBWT**. It is defined in [fast_locate.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/fast_locate.h).

The implementation is based on the original r-index described in:

Travis Gagie, Gonzalo Navarro, and Nicola Prezza: **Fully Functional Suffix Trees and Optimal Text Searching in BWT-Runs Bounded Space**.
Journal of the ACM, 2020. DOI: [10.1145/3375890](https://doi.org/10.1145/3375890)

The r-index stores one **suffix array sample** at the start and end of each **logical run** in the BWT. In contrast, the default `locate()` structure stores **document array samples** at fixed intervals. Because the r-index is based on global properties of the sequences, it must be **rebuilt** whenever the GBWT changes.

In a typical case, the r-index uses **3-4 times more space** than the BWT itself and much more than the default `locate()` structure with sample rate 1024. In a 1000GP GBWT, it can report roughly **1.5 million occurrences/second**. In contrast, the default structure can report ~10 thousand individual occurrences/second or ~100 thousand occurrences/second when reporting ranges of occurrences.

## Construction

### Interface

### Construction tool

## Operations

### Serialization and loading

### Queries
