This project analyses security of candidate SHA-3 hash functions. Several usage modes are possible. For more information on SHA-3 candidate hash functions and project background, see the [official SHA-3 competition webpage](http://csrc.nist.gov/groups/ST/hash/sha-3/index.html).

## Project configuration
* project constant: **200**
* project-specific configuration: [**SHA3** subtree in configuration](Project-SHA3-(configuration\))
* sub-modules: [SHA-3 candidate functions](SHA3-hash-functions)
* usage types  
  * **201** (SHA3_DISTINGUISHER)  
    to be added.
* test vector generation methods  
  * **210** (SHA3_COUNTER)  
    to be added.

## Developer documentation

To be added.

The algorithm must support 
224, 256, 384, and 512-bit message 
digests, and must support a maximum 
message length of at least 264 bits.

The project functionality is separated into several files:
  * **Sha3Project**  
    Main project file, implenets public IProject interface and several usage types.
  * **Sha3Constants**  
    This file contains all the SHA-3 specific constants and declares public pointer to SHA-3-specific settings ( _pSha3Settings_). Should be included by all project files.
  * **Hasher**  
    Provides hashing routines for SHA-3 hash functions. Manages several test vector generation methods. See documentation in code for exact provided functionality.
  * **Sha3Interface**  
    Provides unified access to all SHA-3 hash functions.
  * **hash_functions folder**  
    Cointains subfolders for hash functions source codes as well as meta-header file which includes headers from all used hash functions.