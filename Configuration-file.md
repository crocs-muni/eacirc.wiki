This file holds all configuration directives needed to run EACirc. For project specific parts, see project documentation.

File is formatted as XML document, odrer of the directives is irrelevant, if parent-child relations are kept. The file is validated as XML when loaded -- if not valid, program will refuse to load it.

Exact file name can be found in EACirc constants for files. (currently _config.xml_)

_note: If not said differently, for bool variables is any non-zero value considered as '1'_

### XML strucutre

root element: EACIRC

* **INFO**
  * **DATE**  
    date of computation (descriptive only)
  * **VERSION**  
    EACirc version used for computation (descriptive only)
* **MAIN**
  * **RECOMMENCE_COMPUTATION**  
    1: program recommences computation from saved state (=> implies load_initial_population)  
    0: program starts from clean initial state
  * **LOAD_INITIAL_POPULATION**  
    1: program load initial population from file  
    0: program randomly creates initial population
  * **NUM_GENERATIONS**  
    number of generation to compute in evolution
  * **SAVE_STATE_FREQ**  
    how often to save state of the computaion (immediately after saving the state, GAlib is reseeded to retain determinism and repeatability)
  * **TEST_VECTOR_GENERATION_METHOD**  
    determines the method of generating test vectors (see EACconstants)  
    666: use eStream ciphers to generate test vectors (for detailed settings see section ESTREAM)
  * **QRNG_PATH**  
    path to files with random data, relative from the executed binary or absolute ( _note: path must end with a directory separator_ )  
    only first 10000000 B of each file are used (or less if file is smaller)  
    file names follow pattern _num.bin_ where 0 <= _num_ <= 9
* **RANDOM**
  * **USE_FIXED_SEED**  
    1: fixed seed loaded from these settings should be used  
    0: initial system should be system-generated at the beginning of the computation
  * **SEED**  
    numerical value of seed to use equal or less then ULONG_MAX (~4 294 967 295)  
    seed value is ignored if 0 (even if USE_FIXED_SEED = 1)
  * **PRIMARY_RANDOM_TYPE**  
    determines which pseudo-random number generator should handle all calls to "rand()" in program (see EACconstants)  
    1: Quantum RNG (has MD5-based RNG as fall-back if quantum data is not available)  
    2: Bias RNG (bias factor is set bellow)  
    3: MD5-based RNG
  * **BIAS_RNDGEN_FACTOR**  
    probability of generating 1 over 0 in bias RNG (number 0%-100%)
* **GA**
  * **EVOLUTION_OFF**  
    1: evolution is off, test vector generation and evolution is done every generation (=> implies load_initial_population)  
    0: evolution on
  * **PROB_MUTATION**  
    probability of genome mutation (number between 0.0 and 1.0)
  * **PROB_CROSSING**  
    probability of genome crossing (number between 0.0 and 1.0)
  * **POPULATION_SIZE**  
    number of genomes in a population
* **CIRCUIT**
  * **NUM_LAYERS**  
    total number of layers in a circuit (including input and output layers)
  * **NUM_SELECT_LAYERS**  
    ??
  * **SIZE_LAYER**  
    number of functions allowed in one circuit layer  
    _note: current maximum is 32, due to representing objects by unsigned longs (32 bits)_
  * **SIZE_INPUT_LAYER**  
    number if inputs in the selector layer (these are automatically attached to first bytes of test vectors)
  * **SIZE_OUTPUT_LAYER**  
    number of outputs in the final layer
  * **NUM_CONNECTORS**  
    ??
  * **PREDICTION_METHOD**  
    ?? (see EACconstants)
  * **GENOME_SIZE**  
    size of individual genome  
    (TBD: determine genome size from maximal circuit dimensions)
  * **ALLOW_PRUNNING**  
    1: when saving circuits, save also prunned version of each (version without useless functions and connectors)  
    0: only save full circuits, do not prune
  * **ALLOWED_FUNCTIONS**  
    determines which functions are allowed in the circuits (1=allowed, 0=disallowed)  
     * **FNC_NOP**  
       no operarion - passes input to output unchanged
     * **FNC_OR**  
       bitwise or - logical disjunction/addition of inputs
     * **FNC_AND**  
       bitwise and - logical conjunction/multiplication of inputs
     * **FNC_CONST**  
       constant - passes a constant as output
     * **FNC_XOR**  
       bitwise exclusive or - exclusive logical disjunction/addition of inputs
     * **FNC_NOR**  
       bitwise Pierce - negation of bitwise or of inputs
     * **FNC_NAND**  
       bitwise Sheffer - negation of bitwise and of inputs
     * **FNC_ROTL**  
       rotation left - left bit rotation of the input  
       TBD: how many inputs are allowed?
     * **FNC_ROTR**  
       rotation right - right bit rotation of the input  
       TBD: how many inputs are allowed?
     * **FNC_SUM**  
       sum - addition of all the inputs
     * **FNC_SUBS**  
       substraction - substracts all inputs from the result of the function on the same position one layer above
     * **FNC_ADD**  
       addition - adds all inputs to the result of the function on the same position one layer above
     * **FNC_MULT**  
       multiplication - multiplies all the inputs
     * **FNC_DIV**  
       integral division - divides the result of the function on the same position one layer above by the inputs  
       TBD: really unlimited number of inputs?
     * **FNC_READX**  
       input read - return the input on index equal to input (the only way to access input bytes with bigger indexes than selector layer size)  
       TBD: how many inputs?
     * **TBD: what happened to BITSELECTOR?**
* **TEST_VECTORS**
  * **TEST_VECTOR_LENGTH**  
    length of the test vectors in bytes  
    _note: make sure your length is supported (e.g. eStream requires length divisible by 8)_
  * **NUM_TEST_VECTORS**  
    number of test vectors in a test set  
    TBD: _note: test vectors in a set are generated independently of one another_
  * **TEST_VECTOR_CHANGE_FREQ**  
    number of generations to wait to regenerate test vectors
  * **TEST_VECTOR_CHANGE_PROGRESSIVE**  
    1: change test vectors progressively, more often in the beginning and less often in the end  
    0: change test vectors periodically as set by TEST_VECTOR_CHANGE_FREQ  
    _note: progressive test vector changing does not support state saving_
  * **SAVE_TEST_VECTORS**  
    1: save all the generated test vectors to file  
    0: do not save test vectors to file
  * **BALANCED_TEST_VECTORS**  
    1: test vectors are balanced (50% random, 50% eStream)  
    0: test vectors may not be balanced (determined randomly)  
    TBD: move to ESTREAM
  * **EVALUATE_BEFORE_TEST_VECTOR_CHANGE**  
    1: fitness data is written to file just before test vector change  
    0: fitness data is written to file after changing test vectors
  * **EVALUATE_EVERY_STEP**  
    evaluate population after every evolution step  
    _note: by default, population is evaluated only when test vectors are regenerated_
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