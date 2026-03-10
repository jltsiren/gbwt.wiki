## Documentation

* Data model: [[General|Data Model]] | [[File formats|File Formats]]
* Interface:
  * [[Global settings|Global Settings]]
  * [[Data types|Data Types]]
  * [[Node / path identifiers|Identifiers]]
  * Construction: [[Direct construction|Construction Interface]] | [[Merging|GBWT Merging]] | [[Removing sequences|Removing Sequences]]
  * Queries: [[Low-level queries|Query Interface]] | [[Searching|Search Interface]] | [[Cached GBWT|Cached GBWT]]
  * [[R-index locate structure|Fast Locate]]
  * [[Haplotype generation|Haplotype Generation]]
  * [[Metadata|Metadata]]
* [[Benchmarks|Construction Benchmarks]]
* [[Version history|Version History]]
* [[Ideas that have not been implemented|Other Ideas]]

## Public interface

Everything is in namespace `gbwt`. Use linker option `-lgbwt` to link against the GBWT library.

### Main interface

* [dynamic_gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/dynamic_gbwt.h): Construction interface
* [gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/gbwt.h): Query interface
* [metadata.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/metadata.h): GBWT metadata

### Other operations

* [algorithms.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/algorithms.h): Search algorithms
* [cached_gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/cached_gbwt.h): Cached query interface
* [fast_locate.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/fast_locate.h): R-index locate structure
* [variants.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/variants.h): Support structures for haplotype generation

### Support functions and structures

* [files.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/files.h): File formats
* [support.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/support.h): Support structures
* [utils.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/utils.h): Definitions and utility methods
