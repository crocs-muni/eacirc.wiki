This project analyses security of candidate SHA-3 hash functions. Several usage modes are possible. For more information on SHA-3 candidate hash functions and project background, see the [official SHA-3 competition webpage](http://csrc.nist.gov/groups/ST/hash/sha-3/index.html).

## Project configuration
* project constant: **200**
* project-specific configuration: [**SHA3** subtree in configuration](Project-SHA3-\(configuration\)_eac3)
* sub-modules: [SHA-3 candidate functions](SHA3-hash-functions_eac3)
* usage types  
  * **201** (SHA3_DISTINGUISHER)  
    Find distinguisher between 2 binary streams. Streams are either hash outputs (digests) created according to specified settings or completely random data. Expected test vector output is 0x00 for first stream and 0xff for second stream.  
    _Note: Test vector is never created from 2 different hash outputs. If there is not enough data in already generated digest, warning of trashed data is issued and new hash is computed._
* plaintext types  
  * **210** (SHA3_COUNTER)  
    Hashed plaintext is one 4-byte counter ( _unsigned long_), incremented by 1 for each test vector. Initial counter value is generated randomly.

## Developer documentation

According to SHA-3 competition specification, all candidate algorithms must support 224, 256, 384, and 512-bit message digests, and must support a maximum message length of at least 264 bits. For function-specific information, refer to [hash function table](SHA3-hash-functions_eac3).

The project functionality is separated into several files:
  * **Sha3Project**  
    Main project file, implements public IProject interface and several usage types.
  * **Sha3Constants**  
    This file contains all the SHA-3 specific constants and declares public pointer to SHA-3-specific settings ( _pSha3Settings_). Should be included by all project files.
  * **Hasher**  
    Provides hashing routines for SHA-3 hash functions. Manages several test vector generation methods. See documentation in code for exact provided functionality.
  * **Sha3Interface**  
    Provides unified access to all SHA-3 hash functions.
  * **hash_functions folder**  
    Cointains subfolders for hash functions source codes as well as meta-header file which includes headers from all used hash functions.
