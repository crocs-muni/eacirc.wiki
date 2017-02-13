This project analyses security of candidate eStream ciphers. Several usage modes are possible. For more information on eStream candidates ciphers and project background, see the [official eStream webpage](http://www.ecrypt.eu.org/stream/index.html).

## Project configuration
* project constant: **100**
* project-specific configuration: [**EASTREAM** subtree in configuration](Project-eStream-\(configuration\)_eac3)
* sub-modules: [eStream candidate functions](eStream-ciphers_eac3)
* usage types  
  * **101** (ESTREAM_DISTINGUISHER)  
    Find distinguisher between 2 binary streams. Streams are either ciphertexts created according to specified settings or completely random data. Expected test vector output is _0x00_ for first stream and _0xff_ for second stream.
  * **102** (ESTREAM_PREDICT_KEY)  
    Tries to predict key from ciphertext.  
    _Note: This part of eStream project is not working at the moment!_
  * **103** (ESTREAM_BITS_TO_CHANGE)  
    Bits to change mode.  
    _Note: This part of eStream project is not working at the moment!_
* project-specific evaluators:  
  * **126** (ESTREAM_EVALUATOR_AVALANCHE)  
    Evaluator for analysing avalanche effect.  
    _Note: This part of eStream project is not working at the moment!_
* block ciphers can be tested using eStream project. CIPHER_INIT_FREQ should be set on 0 and PLAINTEXT_TYPE on 3 with bias around 95%. For more information look on [project-specific configuration](Project-eStream-\(configuration\)_eac3)

## Developer documentation

The project functionality is separated into several files:
  * **EstreamProject**  
    Main project file, implenets public IProject interface.
  * **EastreamConstants**  
    This file contains all the eStream specific constants and declares public pointer to eStream-specific settings ( _pEstreamSettings_). Should be included by all project files.
  * **EncryptorDecryptor**  
    Provides encryption and decryption routines for eStream ciphers. See documentation in code for exact provided functionality.
  * **EstreamInterface**  
    Provides unified access to all eStream ciphers.
  * **ciphers folder**  
    Contains files with general macros used in unified cipher interface and subfolders for cipher source codes.
