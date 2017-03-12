This project analyses security of candidate eStream ciphers. Several usage modes are possible. For more information on eStream candidates ciphers and project background, see the [official eStream webpage](http://www.ecrypt.eu.org/stream/index.html).

## Project configuration
* stream `type`: `estream`
* project-specific configuration: [**EASTREAM** subtree in configuration](Project-eStream-\(configuration\))
* [eStream candidate functions](eStream-ciphers)


## Developer documentation

The project functionality is separated into several files:
  * `estream_stream`  
    The main project file, implements [`stream` interface](https://github.com/crocs-muni/eacirc/wiki/Streams). Contains method `next()` for outputing a test vector.
  * `estream_cipher`  
    This file contains links all the eSTREAM ciphers and contains factory that initializes the selected cipher for the computation.
  * `estream_interface`  
    Provides unified access to all eStream ciphers.
  * `ciphers`  
    Contains files with general macros used in unified cipher interface and subfolders for cipher source codes.