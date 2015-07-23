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
       Use this tag if you want to create configs for specific algorithm with other number of rounds than in **ROUNDS**. For each desired algorithm create new **ROUNDS algorithm=""** tag. Only one number can be used in attribute, in tag you can specify multiple rounds as in **ROUNDS** tag. If you have no need for these tags, they don't have to exist. However if you use tag **ROUNDS** you have to also define attribute **algorithm**, otherwise program will end with error. If you define algorithm in this tag as well as in **ALGORITHMS**, program will act as if the algorithm was defined only here.  
* **ADDITIONAL_SETTINGS**
  * **VALUES path=""**  
In case you are in need of generated configs with specific options different, you can set it in this tag. In attribute **path** set path to option in **EACIRC** tag and inside tag list values that will be inserted into the tag. You can use this option zero or more times, if two or more **VALUES** tags are created, then all combinations of options will be generated.
* **WU_IDENTIFIER**  
  You can specify workunit name suffix here. Can be left empty or nonexistent. If specified, generated upload and download script will have this prefix too.    
_Note: Keep in mind that workunit name cannot exceed 63 characters._  
* **CLONES**  
  Sets how many runs of EACirc will be created in single batch. All runs in batch have one config. Use only single number here, otherwise program will terminate. Also, this tag must exist and must be set. Maximum value is limited by C++ _int_ range.  
* **BOINC_APPLICATION**  
  Sets EACirc application on BOINC, for which jobs will be created. At the moment, three possible values can be entered, any other value will fail. Also this tag must exist and can't be empty.  
    * **Possible values:**  
_EACirc_ => Main application used for computations.  
_EACirc_dev_ => EACirc application for testing and debugging.  
_EACirc_cuda_ => EACirc application used for cuda implementation.  

Oneclick will generate configs based on the config you provide. In **EACIRC** tag, modified values will be:
* **NOTES**  
  Human-readable description of config. This value will be used in result processing as algorithm indicator.
* **SPECIFIC_PROJECT**
  * **ALGORITHM_1**
  * **ROUNDS_ALG_1**  
* **ADDITIONAL_SETTINGS**
All tags you specify in this tag will be ovewritten with new value.  

The rest of the config will propagate into resulting configs. Specify your preferences accordingly before using Oneclick.

_**EXAMPLE CONFIGURATION FILE**_

    <?xml version="1.0" ?>
    <ONECLICK>
        <OC_OPTIONS>
            <!-- Files for algorithms from 1 to 5 
                 and rounds from 1 to 10 will be created -->
            <ALGORITHMS>1-5</ALGORITHMS>
            <ROUNDS>1-10</ROUNDS>
            <SPECIFIC_ROUNDS>
                <!-- Files for algorithm 6 with rounds 
                     from 11 to 15 will be created -->
                <ROUNDS algorithm="6">11-15</ROUNDS>
                <!-- Files for algorithm 7 with rounds 1,3,5,6,7 and 9
                     will be created-->
                <ROUNDS algorithm="7">1 3 5-7 9</ROUNDS>
            </SPECIFIC_ROUNDS>
            <ADDITIONAL_SETTINGS>
                <!-- All files will have variants 
                     with 10000 and 20000 generations -->
                <VALUES path="EACIRC/MAIN/NUM_GENERATIONS">
                    10000 20000
                </VALUES>
            </ADDITIONAL_SETTINGS>
            <!-- Names of created workunit will have suffix example -->
            <WU_IDENTIFIER>example</WU_IDENTIFIER>
            <!-- Each created batch will contain 100 jobs -->
            <CLONES>100</CLONES>
            <!-- Jobs will be created for main application -->
            <BOINC_PROJECT>EACirc</BOINC_PROJECT>
        </OC_OPTIONS>
        <EACIRC>
            <!-- Settings common for all jobs -->
        </EACIRC>
    </ONECLICK>
