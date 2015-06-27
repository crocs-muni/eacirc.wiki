This project analyses the security of authenticated encryption candidates from the CAESAR competition (Competition for Authenticated Encryption: Security, Applicability, and Robustness). For more information on CAESAR candidates and competition background, see the [official CAESAR competition webpage](http://competitions.cr.yp.to/caesar.html).

	
CAESAR call for submissions, final (2014.01.27)

2014.04.26 update: The software deadline is moved to 2014.05.15 23:59 GMT.

2014.04.11 update: The software deadline is moved to 2014.04.30 23:59 GMT.

CAESAR (Competition for Authenticated Encryption: Security, Applicability, and Robustness) will identify a portfolio of authenticated ciphers that (1) offer advantages over AES-GCM and (2) are suitable for widespread adoption. Cryptographic algorithm designers are invited to submit proposals of authenticated ciphers to CAESAR. All proposals will be made public for evaluation.

Deadlines

First-round submission PDF files must be received by caesar-submissions at competitions.cr.yp.to between 2014.02.01 and 2014.03.15 23:59 GMT. This email must have subject line precisely round 1 submission: NAME where NAME is replaced by the cipher name. After 2014.03.15 the CAESAR secretary will publish all first-round submissions received, except that the CAESAR secretary may eliminate submissions that do not meet requirements stated in this call.

Reference software implementations must be received by caesar-submissions at competitions.cr.yp.to between 2014.02.01 and 2014.04.15 23:59 GMT. This email must have subject line precisely round 1 software: NAME where NAME is replaced by the cipher name. The CAESAR secretary may eliminate any submission that does not comply with the reference implementation requirements or other requirements stated in this call.

An authenticated cipher is a function with five byte-string inputs and one byte-string output. The five inputs are a variable-length plaintext, variable-length associated data, a fixed-length secret message number, a fixed-length public message number, and a fixed-length key. The output is a variable-length ciphertext.

## Project configuration
* project constant: **300**
* project-specific configuration: [**CAESAR** subtree in configuration](Project-CAESAR-\(configuration\))
* sub-modules: [CAESAR candidates](CAESAR-candidates)
* usage types  
  * **301** (CAESAR_DISTINGUISHER)  
    Find distinguisher between 2 binary streams. Streams are either from authenticated encryption outputs created according to specified settings or completely random data. Expected test vector output is 0x00 for first stream and 0xff for second stream.  
* data types for plaintext/associated data/key/public message number/private message number  
  * **0** (CAESAR_TYPE_ZEROS)  
    Binary zeroes.
  * **1** (CAESAR_TYPE_RANDOM)  
    Data sampled from truly random stream.
  * **2** (CAESAR_TYPE_COUNTER)  
    Arbitrarily long counter implemented as byte array, incremented by 1 for each test vector (as a big binary counter). Initial counter value is zero in all bytes.

## Developer documentation

According to CAESAR competition specification, candidate algorithms can have their own limitations of legth of used objects. For details and function-specific information, refer to [candidates table](CAESAR-candidates).

The project functionality is separated into several files:
  * **CaesarProject**  
    Main project file, implenets public IProject interface and several usage types.
  * **CaesarConstants**  
    This file contains all the CAESAR specific constants and declares public pointer to CAESAR-specific settings ( _pCaesarSettings_). Should be included by all project files.
  * **Encryptor**  
    Provides encryption interface for all CAESAR candidates. Encryption is automatically verified by subsequent decryption and data validation.
  * **CaesarInterface**  
    Provides unified access to all CAESAR candidates.
  * **aead folder**  
    Cointains subfolders for candidates source codes as well as meta-header file which includes headers from all used hash functions. Each sub-folder contains also the information about the designers and implementation version of the candidate.