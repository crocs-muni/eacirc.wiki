This project analyses security of candidate eStream ciphers.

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

Complete configuration of the project can be [found here](Project-eStream-(configuration\)). Some notes of the ciphers can be found in [the table of eStream ciphers](eStream-ciphers).