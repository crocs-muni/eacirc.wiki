This project analyses security of candidate eStream ciphers.

## Project configuration
* project constant: **100**
* project-specific configuration: [**EASTREAM** subtree in configuration](Project-eStream-(configuration\))
* sub-modules: [eStream candidate functions](eStream-ciphers)
* usage types  
  * **101** (ESTREAM_DISTINGUISHER)  
    to be added.
  * **102** (ESTREAM_PREDICT_KEY)  
    to be added.
  * **103** (ESTREAM_BITS_TO_CHANGE)  
    to be added.

## Developer documentation

The project functionality is separated into several files:
  * **EstreamProject**  
    Main project file, implenets public IProject interface.
  * **EastreamConstants**  
    This file contains all the eStream specific constants and declares public pointer to eStream-specific settings ( _pEstreamSettings_). Should be included by all project files.
  * **EncryptorDecryptor**  
    Provides encryption and decryption routines for eStream ciphers. See documentation in code for exact provided functionality.
  * **EstreamInterface**  
    Provides unified access to all eStream ciphers
  * **ciphers folder**  
    Contains files with general macros used in unified cipher interface and subfolders for cipher source codes.