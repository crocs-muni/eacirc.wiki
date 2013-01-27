EACirc is a framework for autmatic search for problem solving circuit via Evolutionary algorithms.

More geneal info will be here. Paste this general part into main README as well.
(add link to wikipedia genetics algorithms)

## EACirc framework documentation

* [**Building instructions**](wiki/Building-EACirc)  
  Step-by-step instructions for building EACirc in MS Visual Studio, Qt Creator or GNU Make.
* [**Running instructions**](wiki/Running-EACirc)  
  Basic run requirements, command line arguments.
* [**Recommencing computation**](wiki/Recommencing-computation)  
  It is possible to continue the computation wron the save state without the loss of determinism and reproducibility.
* [**LaBAK@BOINC**](wiki/BOINC-notes)  
  Notes for running the project on LaBAK's BOINC server.

### Framework development documentation
* [**Framework components**](wiki/Framework-components)  
  Components of EACirc, globally accessible resources.
* [**Main computation loop**](wiki/Main-computation-loop)  
  Description of main program loop, order of actions.
* [**Projects**](wiki/Projects)  
  Interface and requirements for project modules.
* [**Testing EACirc**](wiki/Testing-EACirc)  
  Build-in self-tests using Catch testing framework.
* [**Third party libraries**](wiki/Third-party-libraries)
  Description, licence and credits of used third-party libraries.
  
### Program files structure
* [**Configuration file**](wiki/Configuration-file)  
  Holds all configuration directives needed to run EACirc. For project specific parts, see project documentation.
* [**State file**](wiki/State-file)  
  Holds complete state of all random generators, seeds and basic run info.
* [**Population file**](wiki/Population-file)  
  Holds basic population info and full genomes (no statistics!).
* [**Score files**](wiki/Score-files)  
  Result files with average and best scores, galib log file.
* [**Circuit files**](wiki/Circuit-files)  
  Generated circuits, ideal for static testing or other use.
* [**Other files**](wiki/Other-files)  
  Fraction file, log file, test vector files.
  
## Project specific docementation

* [**Project eStream**](wiki/projects/Project-eStream)  
  Security of eStream ciphers.
* **Project SHA-3**  
  Security of SHA-3 hash candidates. Project yet to be added.

## Authors
* **Martin Čermák**  
  2012-now (CUDA support)
* **Matěj Prišťák**  
  2011-2012 (object model and refactoring, batch mode for BOINC via XML, eStream candidates testing)
* **Tobiáš Smolka**  
  2011-now (BOINC related support)
* **Petr Švenda**  
  2008-now (project lead, initial implementation)
* **Martin Ukrop**  
  2012-now (TBD)