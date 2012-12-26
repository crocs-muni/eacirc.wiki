EACirc is able to save complete computation state to disk and recommence computation from such state later.

## Computation determinism

The entire run can be repeated bit-to-bit, providing theese criteria are met:
* **seeding**  
  Program is set to run from fixed seed and the same main seed as in previous run is provided.
* **quantum random data**  
  If pre-generated quantum random number data is used, the same data is provided now as was provided in the previous run.

An alternative bit-to-bit computatuion is recommencing the initial state of previous computation (that is, loading state and initial population and providing same configuration file and random number data files).

## Loading and saving computation state

To load saved state, use directive in configuration file.
To fully recommence saved computation, the following files are needed:
* **configuration file** (config.xml)  
  Most of the configuration settings must be same as in original computation (e.g. circuit settings), some may be changed intentionally (e.g. mutation probability). Best practise is to provide the original config file with settings in \<MAIN\> changed appopriately.
* **state file** (state.xml)  
  This file stores basic run attributes, seeds and state of all random generators. Current generation number is saved for cases when computation is interrupted (so that user knows what fraction of computation succeeded and can continue).
* **population file** (population.bin)  
  Current population of circuits prefixed by basic information about individuals (size and amount).
* **quantum random data files** (qrng-0.bin, ...) - optional  
  In order to provide fully deterministic and repeatable run, the same pre-generated quantum random number data should be used (otherwise the quantum random generator state loaded is useless). Important only if pre-generated random number data are used.
* **score files** (scores.log, avgfitgraph.txt, ...) - optional  
  If score and fitness files are provided, new scores are added to existing files.

### Saving state

When saving coputation state, only **state file** and **population file** is created automatically. **Configuration file** and other files if needed (namely **quantum random data files** and **score files**) should be archived as well. For details see section _Loading state_. 

## State files structure

### Population file (population.bin)

The population file begins with population size on the first line and genome size on second line. These attributes are followed by individual genomes, one per line.

### State file (state.xml)

* **generations_required**  
  number of generations planned to run/evolve
* **generations_finished**  
  number of generation already evolved (0 for initial pre-evolution state)
* **main_seed**  
  seed used for main random generator (which is used to seed the entire program)  
  this is the _ONLY_ source of randomness in the entire program
* **current_galib_seed**  
  current seed used for GAlib (usually generated and set just before saving the state so that correct loading is possible)
* **random_generators**  
  current full state of all random generators  
  order of generators: mainGenerator, randomGenerator, biasRandomGenerator

### Structure of generators

Each generator element has 2 basic attibutes:
* **type**  
  constant for generator type, used for parsing the generator
* **description**  
  brief generator description in human-readable form

The list of generator-specific elements follow:

* **original_seed**  
  seed used to initialize the generator at the beginning
* **accumulator_state**  
  current state of generator specific entropy-holding values  
  usually in form of decadic numbers separated by spaces
  * **length**  
    length of the internal accumulator
  * **position**  
    current position in internal accumulator, if needed
* **qrng**  
  attributes related to quantum random data
  * **true_qrng** (attribute)  
    1: using pre-generated quantum random number data  
    0: not using pre-generated data (=> is pseudorandom MD5-based)
  * **data_path**  
    path to pre-generated quantum random number data file, if they are used
  * **file_index**  
    index of the QRND file currently used
* **chance_for_one**  
  chance of generating one over zero in bias generator (0% - 100%)
* **internal_rng**  
  internal sub-generator, if one is used (follows general generator structure again)
