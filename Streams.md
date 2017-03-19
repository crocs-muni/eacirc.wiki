Streams classes are used for managing test vectors, their generation, saving and loading.

Streams are identified by `type` in EACirc configuration file. Every stream has to be inheritted from abstract `stream` interface and provide implementation at least to method `next()` and _osize()_. Streams may be encapsulated to other streams, such as "plaintext generator" stream or postprocessed by output modification stream.

Generalisation of data generation allows higher customizability and code reduction due to reusage of commonly used streams (like counter plaintext).

## Cryptographical function streams

Specific streams are dedicated to cryptographical contests eStream, SHA3 and CAESAR. Similar set of function is implemented in block ciphers stream. These streams are described in dedicated pages.

* [Block ciphers](Block-ciphers) with config keyword `block`
* [eStream](eStream) with config keyword `estream`
* [SHA-3](SHA3) with config keyword `sha3`
* [CAESAR](CAESAR) is currently not supported


## Streams for generation of the input (keys, plaintexts...)

* `file-stream`
* `true-stream` and `false-stream`
* `mt19937-stream` and `pcg32-stream`
* `counter`
* `sac`
* `sac-fixed-position`
* `sac-2d-all-positions`

## Streams for postprocessing of the output

* `column-stream`
* `column-fixed-position`
