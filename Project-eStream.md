This project analyses security of candidate eStream ciphers.

[table of eStream ciphers](wiki/eStream-ciphers)

### Configuration file settings
* **EASTREAM**
  setting specific to eStream project in EACirc framework  
  used only if eStream test vector generation method (666) is activated  
  * **ESTREAM_USAGE_TYPE**  
    determines how to use eStream (see EACconstants)  
    667: TESTVECT_ESTREAM_DISTINCT  
    668: TESTVECT_ESTREAM_PREDICT_KEY  
    669: TESTVECT_ESTREAM_BITS_TO_CHANGE
  * **ALGORITHM_1**  
    algorithm to use (see eStream table of ciphers)  
    99: random input
  * **ALGORITHM_2**  
    2nd algorithm to use (if 2 are needed, see eStream table of ciphers)  
    99: random input
  * **LIMIT_NUM_OF_ROUNDS**  
    1: algorithms will run only a limited number of rounds  
    0: algorithms will run unrestrained, i.e. as originally designed
  * **ROUNDS_ALG_1**  
    number of rounds for the 1. algorithm (if limited)
  * **ROUNDS_ALG_2**  
    number of rounds for the 2. algorithm (if limited)
  * **PLAINTEXT_TYPE**  
    plaintext content for ciphers  
    0: stream of zeroes  
    1: stream of ones  
    2: stream of random data  
    3: stream of biased random data
  * **KEY_TYPE**  
    key content for ciphers (see plaintext types)
  * **IV_TYPE**  
    initialization vector content for ciphers (see plaintext types)