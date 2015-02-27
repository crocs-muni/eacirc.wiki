Root element = **ONECLICK**. Must contains tags **OC_OPTIONS** and **EACIRC**.  
Oneclick uses EACirc constants for algorithms and projects. Project and algorithm constants can be found in project documentation ([EACirc wiki](https://github.com/crocs-muni/EACirc/wiki)), described options of **EACIRC** tag are [here](https://github.com/crocs-muni/EACirc/wiki/Configuration-file-(XML)).  

You can find sample configuration file for Oneclick in *Oneclick/sample_configs* directory. Tag **OC_OPTIONS** has these options:  
* **ALGORITHMS**  
  Sets for which algorithms configuration files will be created. For each algorithm will be created configs with rounds specified in next tag. This tag can be left empty and doesn't have to exist.  
_Note: In this tag you can use dash to denote range. 10-12 will be interpreted as 10 11 12. You can combine dash with single digits: 1-3 5-8 10 15 is valid, will be interpreted as 1 2 3 5 6 7 8 10 15_.  
* **ROUNDS**  
  Sets for which rounds will be created configs. Each pair (algorithm , round) will have it's own config file. Tag can be empty or nonexistent.  
_Note: Range can be used same as in ALGORITHMS_.  
* **SPECIFIC_ROUNDS**  
  * **ROUNDS algorithm=""**  
       Use this tag if you want to create configs for specific algorithm with other number of rounds than in **ROUNDS**. For each desired algorithm create new **ROUNDS algorithm=""** tag. Only one number can be used in attribute, in tag you can specify multiple rounds as in **ROUNDS** tag. If you have no need for these tags, they don't have to exist. However if you use tag **ROUNDS** you have to also define attribute algorithm, otherwise program will end with error. If you define algorithm in this tag as well as in **ALGORITHMS**, program will act as if the algorithm was defined only here.  
* **ADDITIONAL_SETTINGS**  
  * **VALUES path=""**  

* **NUM_GENERATION**  
  You can recreate configs for different number of generations. You can specify just single number here or you can use dashes, but is recommended not to (1000-10000 will create vast amount of configs). Tag can be empty or nonexistent, but then, no configs will be created.  
_Note: Specify number of generations in this tag even if you use only single number of generations. Number of generations specified in EACirc part of the config will be always overwritten and not taken into account._
* **WU_IDENTIFIER**  
  You can specify workunit name suffix here. Can be left empty or nonexistent.  
_Note: Keep in mind that workunit name cannot exceed 63 characters._  
* **CLONES**  
  Sets how many runs of EACirc will be created in single batch. All runs in batch have one config. Use only single number here, otherwise program will terminate. Also, this tag must exist and must be set. Maximum value is limited by C++ _int_ range.

Oneclick will generate configs based on the config you provide. In **EACIRC** tag, modified values will be:
* **NOTES**  
  Human-readable description of config. This value will be used in result processing as algorithm indicator.
* **NUM_GENERATIONS**
* **SPECIFIC_PROJECT**
  * **ALGORITHM_1**
  * **ROUNDS_ALG_1**  

The rest of the config will propagate into resulting configs. Specify your preferences accordingly before using Oneclick.