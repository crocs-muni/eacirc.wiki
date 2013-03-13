This file holds all configuration directives needed to run EACirc. For project specific parts, see project documentation.

File is formatted as XML document, odrer of the directives is irrelevant, if parent-child relations are kept. The file is validated as XML when loaded -- if not valid, program will refuse to load it.

Exact file name can be found in EACirc constants for files. (currently _config.xml_)

_note: If not said differently, for bool variables is any non-zero value considered as '1'._

## XML strucutre

root element: EACIRC

Project-specific settings are added separate subtrees linked to the root element. Their structure is described in project documentation.

* **INFO**
  * **DATE**  
    date of computation (descriptive only)
  * **VERSION**  
    EACirc version used for computation (descriptive only)
  * **NOTES**  
    developer notes (descriptive only)
* **MAIN**
  * **PROJECT** 
    determines which project will be used to generate test vectors  
    _note: Particular project constatns can be found in project documentation._
  * **EVALUATOR**  
    determines the algorithm to use when evaluating circuits  
    _note: Evaluator constants and description can be found in [evaluator description](Evaluator-description)_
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
* **RANDOM**
  * **USE_FIXED_SEED**  
    1: fixed seed loaded from these settings should be used  
    0: initial system should be system-generated at the beginning of the computation
  * **SEED**  
    numerical value of seed to use equal or less then ULONG_MAX (~4 294 967 295)  
    seed value is ignored if 0 (even if USE_FIXED_SEED = 1)
  * **BIAS_RNDGEN_FACTOR**  
    probability of generating 1 over 0 in bias RNG (number 0%-100%)
  * **QRNG_PATH**  
    path to files with random data, relative from the executed binary or absolute ( _note: path must end with a directory separator_ )  
    only first 10 MB of each file are used (or less if file is smaller)  
    file names follow pattern _Random<num>.bin_ where 0 <= _<num>_ <= maxIndex and <num> has left zeroes up to width of maxIndex  
    more than one path can be entered, separated by semicolon (in this case, they are considered as alternatives)
  * **QRNG_MAX_INDEX**  
    maximal index of random data file (not total number of files!)
* **CUDA**  
  * **ENABLED**  
    1: CUDA support enabled  
    0: CUDA support disabled
  * **TBD**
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
  * **GENOME_SIZE**  
    size of individual genome  
    (TBD: determine genome size from maximal circuit dimensions)
  * **NUM_LAYERS**  
    total number of layers in a circuit (including input and output layers)
  * **NUM_SELECT_LAYERS**  
    number of layers with input instructions (? TBD)
  * **SIZE_LAYER**  
    number of functions allowed in one circuit layer  
    _note: current maximum is 32, due to representing objects by unsigned longs (32 bits)_
  * **SIZE_INPUT_LAYER**  
    number if inputs in the selector layer (these are automatically attached to first bytes of test vectors)
  * **SIZE_OUTPUT_LAYER**  
    number of outputs in the final layer
  * **NUM_CONNECTORS**  
    determines number of connectors between two layers (? TBD)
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
     * **BITSELECTOR**  
       TBD: description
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
* **TEST_VECTORS**
  * **INPUT_LENGTH**  
    length of the test vectors in bytes  
  * **OUTPUT_LENGTH**  
    length of the expected outputs in bytes  
    _note: This may be different than circuit output size._  
  * **SET_SIZE**  
    number of test vectors in a test set  
  * **SET_CHANGE_FREQ**  
    number of generations to wait to regenerate test vectors
  * **SET_CHANGE_PROGRESSIVE**  
    1: change test vectors progressively, more often in the beginning and less often in the end  
    0: change test vectors periodically as set by TEST_VECTOR_CHANGE_FREQ  
    _note: Progressive test vector changing does not support state saving._
  * **SAVE_TEST_VECTORS**  
    1: save all the generated test vectors to file  
    0: do not save test vectors to file
  * **EVALUATE_BEFORE_TEST_VECTOR_CHANGE**  
    1: fitness data is written to file just before test vector change  
    0: fitness data is written to file after changing test vectors
  * **EVALUATE_EVERY_STEP**  
    evaluate population after every evolution step  
    _note: By default, population is evaluated only when test vectors are regenerated._