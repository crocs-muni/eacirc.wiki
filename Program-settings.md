Description of program run settings stored in file _config.xml_.

* **INFO**
  * **DATE**  
    date of computation (descriptive only)
  * **VERSION**  
    EACirc version used for computation (descriptive only)
* **MAIN**
  * **LOAD_STATE**  
    1: program recommences computation from saved state (=> load state.xml)  
    0: program starts from clean initial state 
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
    maximal size if genome (TBD: determine genome size from maximal circuit dimensions)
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

***

Short description of directives in config.xml
(so far only copy of email from Matej Pristak)

**********************
### RANDOM_GENERATOR

 - RANDOM_SEED - konkretny seed, ktory sa ma pouzit (napr. 639578532)

 - USE_FIXED_SEED - 1/0, pokial chces pouzit fixny seed, alebo nie, fixny seed je  primarne zo suboru LastSeed.txt, sekundarne z direktivy RANDOM_SEED

 - QRGBS_PATH je cesta ku suborom s binarnymi nahodnymi datami (ich pocet a nazvy su zadratovane niekde v rndgen classe)

 - RNDGEN_TYPE - myslim, ze sa zhoduje s definami z SSGlobals.h:  
//RNDGEN CONSTANTS  
\#define CRNDGEN 1  
\#define BIASGEN 2

 - BIAS_RNDGEN_BIAS_FACTOR je v praci popisany afaik

 - GA_CONFIG by mal byt jasny dufam

**********************
### GA_CIRCUIT_CONFIG

v nom je vacsina z povodneho projektu, tak by k tomu niekde este inde mal byt navod snad, ale co som ja menil/pridaval:

 - NUM_ALG_ROUNDS a NUM_ALG_ROUNDS2 - to je pocet kol pre algoritmy c.1 a c.2, premieta sa do premennej numRounds v ramci tej base classy pre estream sifry - takze ju vsetky sifry vidia a pokial sa s nimi pracuje, je na nich, ci tuto informaciu vyuziju (tj. treba dokodit). V mojej verzii bolo obmedzenie na kola len v niektorych (viz. text prace).

 - SAVE_TEST_VECTORS bol myslim v praci popisany

 - GENER_CHANGE_SEED - ci sa ma menit seed pre galib pri pregenerovavani testovacich vektorov

 - TEST_VECTOR_GENERATION_METHOD sa musi zhodovat s \#define ESTREAM_CONST 666 v estream-interface.h - znaci, ze chceme pracovat s estream siframi:)

 - TEST_VECTOR_LENGTH je ake dlhe budu vystupy jednotlivych sifier, tu je treba si dat pozor, aby tieto dlzky sifry podporovali - vacsinou su to napr. nasobky 4, alebo 8B

 - TEST_VECTOR_BALANCE - z celej mnoziny vygenerovanych testovacich vektorov, ma sa robit statistika a nasledne vybalancovavat pocet vygenerovanych vektorov? tj. aby boli pocty 50%/50%? V pripade, ze toto vypnes, musis pocitat (U DISTINGUISHERU) s tym, ze pokial nechas nahodne vygenerovat 100 vektorov, tak dostanes pri prvej generacii napr. 46/54, potom 55/45, 41/59, 49/51, 52/48, 61/39 atd. Co sa bude diat je, ze v kazdom z nich sa s velkou pravedpodobnostou nauci algoritmus akurat triafat, ktorych je prave viac a nebude ich rozlisovat na zaklade nicoho ineho.

 - ESTREAM_ALGORITHM a ESTREAM_ALGORITHM2 je asi jasne

 - ESTREAM_INPUTTYPE - vstupy do funkcii - malo by zodpovedat tomuto:  
\#define ESTREAM_GENTYPE_ZEROS 0  
\#define ESTREAM_GENTYPE_ONES 1  
\#define ESTREAM_GENTYPE_RANDOM 2  
\#define ESTREAM_GENTYPE_BIASRANDOM 3

 - ESTREAM_KEYTYPE - pouzity kluc - viz. ESTREAM_INPUTTYPE

 - ESTREAM_IVTYPE - pouzity IV - viz. ESTREAM_INPUTTYPE

 - ESTREAM_GENERATION_METHOD - je to zaklad... akym sposobom sa maju testovacie vektory generovat? Pre podrobnosti viz. kod:  
\#define TESTVECT_ESTREAM_DISTINCT 667  
\#define TESTVECT_ESTREAM_PREDICT_KEY 668  
\#define TESTVECT_ESTREAM_BITS_TO_CHANGE 669

 - TEST_VECTOR_CHANGE_GENERATION - ako casto sa ma generovat nova mnozina testovacich vektorov - cislo zavisi od nastavenia TVCG_PROGRESSIVE, pokial je tato 0, tak TEST_VECTOR_CHANGE_GENERATION urcuje presne, kolku generaciu sa vzdy budu generovat, napr. pri 100 sa budu vzdy po 100, 200, 300, 400... menit. V pripade, ze je TVCG_PROGRESSIVE = 1, tak je to nejaka funkcia, ktora sa zvysuje podla nastaveneho cisla roznou rychlostou - je potreba vyskusat - v podstate je to na to, aby sa na zaciatku menili rychlejsie a na konci pomalsie.

 - EVALUATE_EVERY_STEP je asi jasne, zapise sa a vyhodnoti po kazdom kroku, nie len po pregenerovani novych testovacich vektorov (co je defaultne nastavenie).