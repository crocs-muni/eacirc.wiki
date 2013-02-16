### Project constatnt: **101**

Configuration settings for eStream project in EACirc:
* **EASTREAM**
  * **ESTREAM_USAGE_TYPE**  
    determines how to use eStream (see EACconstants)  
    667: TESTVECT_ESTREAM_DISTINCT  
    668: TESTVECT_ESTREAM_PREDICT_KEY  
    669: TESTVECT_ESTREAM_BITS_TO_CHANGE
  * **CIPHER_INIT_FREQ**  
    0: ciphers are initialized with IV and key just once, at the beginning of computation  
    1: ciphers are reinitialized with new IV and key for every test set  
    2: ciphers are reinitialized with new IV and key for every test vector  
    _note: state saving and loading not supported when CIPHER_INIT_FREQ = 0_
  * **ALGORITHM_1**  
    algorithm to use (see [table of ciphers](eStream-ciphers))  
    99: random input
  * **ALGORITHM_2**  
    2nd algorithm to use (if 2 are needed; see [table of ciphers](eStream-ciphers))  
    99: random input
  * **BALANCED_TEST_VECTORS**  
    1: test vectors are balanced (50% random, 50% eStream)  
    0: test vectors may not be balanced (determined randomly)  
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
  * **GENERATE_STREAM**  
    0: normal mode  
    1: datastream generation mode - generate infinite stream of ciphertexts according to settings to _cout_ (used for statistical testig, e.g. Dieharder)  
    _note: This mode prevents evolution from starting and must be ended by killing the program externally._
  * **STREAM_SIZE**  
    0: geerate unlimited stream  
    n: minimal size of generated stream (in bytes)  
    _note: This directive is considered only if GENERATE_STREAM=1._

_note: Make sure you use supported test vector length (eStream requires length divisible by 8)._