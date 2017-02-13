This page gives a brief description of EACirc's internal structure.

After running EACirc the _Main_ source parses the command line arguments and runs alternative flows if necessary (self-testing). Then _Main_ creates one instance of _EACirc_ object, makes it load configration, initialize and then run. The 'run-loop' in _EACirc_ object interleaves evolution, test vector generation, population evaluation and state saving as needed ([detailed accounts here](Main-computatuion-loop_eac3)).

Evolution and basic population statistics are handled by [GAlib](Third-party-libraries_eac3).

Test vector generation is managed by the system of _Projects_. Each project represents a research topic. All projects implement the base _IProject_ interface, but they can have many source files and separate confifuration subtrees in configuration file. For project-specific information, see the Projects section in [wiki Home](Home_eac3).

When circuits are to be evaluated, they are interpreted from their numeric form (in _CircuitGenome_) and then their fitness is measured using an evaluator specified in configuration file. All evaluators inherit from _IEvaluator_. Description of evaluator units can be [found here](Evaluators_eac3). 

Note: Evaluators are independent from projects.

## Gloably accessible resources

To ease the programming, certain data (settings, logger, random generators, ...) and common library functions are widely available. State of these resources is managed (saved/loaded) by the framework.

### Logger, settings and generators

After including _EACglobals.h_, you have access to following resources:
* **constants**  
  Assortment of general constants (filenames, projects, evaluators, functions, ...) included from _EACconstants.h_.
* **status words**  
  Constants for error status with function _ErrorToString(int)_ included from _Status.h_.
* **random generators**  
  * **mainGenerator**  
    Unbiased generator intended primarily for seeding other generators and objects. It should NOT be used for basic random operations. Initialized at state initialization of EACirc according to external seed or system time. Internally impleneted as MD5-based generator.
  * **rndGen**  
    All-purpose UNBIASED random generator. Initialized at state initialization of EACirc.
  * **biasRndGen**  
    All-purpose BIASED random generator. Initialized at state initialization of EACirc.
  * **lutRndGen**  
    All-purpose BIASED/UNBIASED random generator. Initialized at state initialization of EACirc.
    Randomness controled by number of ones (LUT_HW: 0 -worst, 262144 - best).  
* **mainLogger**  
  Main EACirc logging service. Logging stream can be accessed via _mainLogger.out()_ (use output operator _<<_). Flushing the stream causes written data to be prefixed by current time and then flushed. In EACirc, four main types of logs are distinguished by parameter for the _out()_ method:  
  * _LOGGER_INFO_ (operation successfull, just informing the user)
  * _LOGGER_WARNING_ (operation error, recoverable - possibly something, that may just imply some error somewhere)
  * _LOGGER_ERROR_ (execution error, unrecoverable - program should end without finishing computation)  
  * _other_ (no prefix in logger output, accessed by using the _out()_ method without any parameters)
* **pGlobals**  
  Pointer to global memory with settings, test vectors and statistics.
  * **settings**  
    Data structure with EACirc and project settings (arrangement corresponding to [configuration file](Configuration-file-(XML\)_eac3) with some additional extra information (see code header for further details).  
    _Important: The consistency of extra information is maintained manually by the programmer._
  * **stats**  
    Statistics of current generation. For more details, see documentation in code.
  * **testVectors**  
    Arrays of unsigned chars containing current test vector set - inputs, expected outputs, circuit outputs and a boolean indicating new set has been generated. Also includes pointers to arrays used in circuit execution (located here to prevent multiple reallocations).
  * **evaluator**  
    Evaluator allocated according to settings in configuration file. May point to project-specific evaluator, if such configuration is used.
  * **precompPow**  
    Precomputed powers of two to make computations faster.

### Common functions

Common functions used in the project are implemented in _CommonFnc_. For detailed description, see documentation in code.

### XML manipulation functions

If you only need XML datatypes (TiXMLElement, etc.) include _tinyxml.h_. If you need functions to load/save XML structures or functions manipulating XML structures, include utility source _XMLProcessor.h_ (detailed documentation of these function is in the header itself).
