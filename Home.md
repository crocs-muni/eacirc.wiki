[[img/logo-home.png|alt=EACirc logo]]

EACirc is a framework for automatic problem solving. It uses supervised learning techniques based on evolutionary algorithms to construct and optimize software circuits in order to solve the given problem.

Problems are solved by the means of hardware-like circuits - small, software-emulated circuits consisting of gates and interconnecting wires transforming input data into desired output data. The layout of these circuits is designed randomly at first. They are subsequently optimized in the process of supervised learning (inputs are provided alongside with correct outputs) until the the desired success rate is achieved. 

The learning stage incorporates genetic programming principles:  
* a handful of these circuits (circuit 'population') is considered simultaneously;
* each individual circuit is evaluated on the data and its 'fitness' is determined by comparison of its outputs with the expected outputs;
* individuals with low 'fitness' are deleted (survival of the fittest);
* individuals with high 'fitness' are altered ('sexiual crossover' and a small chance of 'mutation');
* the process starts over with this new 'generation' of circuits.

## EACirc Framework

The EACirc framework consists of main application and several supporting tools and scripts. The modular design allows for easy addition of new problem modules ('projects') and output interpretation modules ('evaluators'). Currently, the project has following main parts:
* **EACirc** - the main application, constructs circuits using evolutionary principles.
* **utils** - set of scripts and small programs used for results processing.

## EACirc framework user documentation
* [**Building instructions**](wiki/Building-EACirc)  
  Step-by-step instructions for building EACirc in MS Visual Studio, Qt Creator or GNU Make.
* [**Running instructions**](wiki/Running-EACirc)  
  Basic run requirements, command line arguments.
* [**Recommencing computation**](wiki/Recommencing-computation)  
  It is possible to continue the computation wron the save state without the loss of determinism and reproducibility.

## Framework development documentation
* [**Framework components**](wiki/Framework-components)  
  Components of EACirc, globally accessible resources.
* [**Circuit back-end**](wiki/Circuit-back-end)  
  Basic principles of circuits and their representation.
* [**Projects**](wiki/Projects)  
  Interface and requirements for project modules.
* [**Evaluators**](wiki/Evaluators)  
  Evaluator interface and description of standard evaluators.
* [**CUDA support**](wiki/CUDA-support)  
  Details of CUDA support for evaluating circuits.
* [**Testing EACirc**](wiki/Testing-EACirc)  
  Build-in self-tests using Catch testing framework.
* [**Known bugs**](wiki/Known-bugs)  
  Bugs we know about but will not fix in foreseeable future.
* [**Third party libraries**](wiki/Third-party-libraries)  
  Description, licence and credits of used third-party libraries.
* [**Input/Output files structure**](wiki/Program-files-structure)  
  EACirc produces number of output files containing circuits, statistics and saved state.
  
## Project specific docementation
* [**Block ciphers generator**](wiki/Block-ciphers-generator)  
  Security of well-known (AES, DES) block functions.
* [**Project eStream**](wiki/Project-eStream)  
  Security of eStream ciphers.
* [**Project SHA-3**](wiki/Project-SHA3)  
  Security of SHA-3 hash candidates.
* [**Project CAESAR**](wiki/Project-CAESAR)  
  Security of authenticated encryption candidates.
* [**Project Files**](wiki/Project-Files)  
  Creating test vectors from external files.

## Supporting tools, scripts, published work
* [**Automation tools**](https://github.com/crocs-muni/eacirc-utils)  
  Supporting script: downloading and processing results.
* [**Published work**](http://crcs.cz/wiki/doku.php?id=public:research:eacirc:papers)  
  Published papers and presentations about EACirc.

## Authors
The framework is developed at the [Centre for Research on Cryptography and Security (formerly Laboratory of Security and Applied Cryptography)](https://www.fi.muni.cz/research/crocs/), [Masaryk University](http://www.muni.cz/), Brno, Czech Republic.

* **Petr Švenda** 2008-now (project lead, initial implementation)
* **Jiří Novotný** 2014-now (build system, CUDA, main developer)
* **Michal Hajas** 2015-now (Java bytecode emulator)
* **Dušan Klinec** 2012-now (polynomial distinguisher)
* **Karel Kubíček** 2014-now (TEA, metaheuristics)
* **Ľubomír Obrátil** 2014-now (RTT, Oneclick)
* **Marek Sýs** 2013-now (statistics evaluation, polynomials)
* **Martin Ukrop** 2012-now (framework model, refactoring, SHA-3 & CAESAR candidates testing, supporting tools)

Former participation:
* **Milan Čermák** 2012-2013 (CUDA)
* **Ondrej Dubovec** 2011-2012 (SHA-3 candidates testing)
* **Matěj Prišťák** 2011-2012 (object model and refactoring, XML support, eStream candidates testing)
* **Zdenek Říha** 2013-2016 (Java bytecode emulator)
* **Tobiáš Smolka** 2011-2012 (BOINC related support)