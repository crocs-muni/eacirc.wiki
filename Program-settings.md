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
    which pseudo-random number generator should handle all calls to "rand()" in program?  
    1: Quantum RNG (has MD5-based RNG as fall-back if quantum data is not available)  
    2: Bias RNG (bias factor is set bellow)  
    3: MD5-based RNG
  * **BIAS_RNDGEN_FACTOR**  
    probability of generating 1 over 0 in bias RNG (number 0%-100%)
* **GA**
* **CIRCUIT**
* **TEST_VECTORS**
* **EASTREAM**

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