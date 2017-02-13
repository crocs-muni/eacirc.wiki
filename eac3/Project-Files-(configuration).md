Configuration settings for SHA-3 project in EACirc:
* **FILES**  
  * **USAGE_TYPE**  
    determines how to use files project  
    401: 2 distinguisher mode - tries to find distinguisher between 2 files
  * **FILENAME_1**  
    name of the file for binary stream 1
  * **FILENAME_2**  
    name of the file for binary stream 2
  * **BALLANCED_TEST_VECTORS**  
    1: test vectors are balanced (equal part from each file)  
    0: test vectors may not be balanced (determined randomly)
  * **USE_FIXED_INITIAL_OFFSET**  
    1: use fixed initial reading offset for file determined by INITIAL_OFFSET_1/2  
    0: generate initial reading offset at random
  * **INITIAL_OFFSET_1**  
    initial reading offset for file 1 (used if USE_FIXED_INITIAL_OFFSET=1)
  * **INITIAL_OFFSET_2**  
    initial reading offset for file 2 (used if USE_FIXED_INITIAL_OFFSET=1)