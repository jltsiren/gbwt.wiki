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

* [dynamic_gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/dynamic_gbwt.h): Construction interface
  * Includes [gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/gbwt.h)
* [cached_gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/cached_gbwt.h): Cached query interface
  * Includes [gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/gbwt.h)
* [fast_locate.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/fast_locate.h): R-index locate structure
  * Includes [gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/gbwt.h)
* [gbwt.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/gbwt.h): Query interface
  * Includes [algorithms.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/algorithms.h)
  * Includes [files.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/files.h)
  * Includes [metadata.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/metadata.h)
* [algorithms.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/algorithms.h): Search algorithms
  * Includes [support.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/support.h)
* [variants.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/variants.h): Support structures for haplotype generation
  * Includes [utils.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/utils.h)
* [files.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/files.h): File formats
  * Includes [utils.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/utils.h)
* [metadata.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/metadata.h): GBWT metadata
  * Includes [support.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/support.h)
* [support.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/support.h): Support structures
  * Includes [utils.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/utils.h)
* [utils.h](https://github.com/jltsiren/gbwt/blob/master/include/gbwt/utils.h): Definitions and utility methods
