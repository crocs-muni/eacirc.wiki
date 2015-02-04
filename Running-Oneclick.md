When you have Oneclick built to your liking you can proceed to creating work using it.

Oneclick run composes of four steps.  
  * 1. Generation of configuration files for EACirc  
  * 2. Creation of workunits on BOINC server  
  * 3. Downloading results from BOINC  
  * 4. Result processing  

To start it you will need configuration file or directory with results to be processed.

##Command-line arguments
Binary takes two or three arguments (whether you want to see log in console or not)
* **-log2c**  
  Enables logging to console during binary run. If left empty or other keyword is used, log will be stored only in         default file _oneclick.log_.
* **-g or -p**  
  Sets mode for Oneclick. Use -g when generating configuration files and upload/download scripts (steps 1.-3.) or -p for result processing (after downloading results from BOINC).
* **path**  
  Path to either configuration file (when -g is set as mode) or to directory with downloaded results (-p).  

##Config setup (XML)
Root element = Oneclick. Must contains tags **OC_OPTIONS** and **EACIRC**.  
Oneclick uses EACirc constants for algorithms and projects. Project and algorithm constants can be found in project documentation ([EACirc wiki](https://github.com/crocs-muni/EACirc/wiki)), described options of **EACIRC** tag [here](https://github.com/crocs-muni/EACirc/wiki/Configuration-file-(XML)).  

You can find sample configuration file for Oneclick in it's directory (Oneclick/config_0_1.xml). Tag **OC_OPTIONS** has these tags:  
* **ALGORITHMS**  
  Sets for which algorithms configuration files will be created. For each algorithm will be created configs with rounds specified in next tag. This tag can be left empty and doesn't have to exist.  
_Note: In this tag you can use dash to denote range. 10-12 will be interpreted as 10 11 12. You can combine dash with single digits: 1-3 5-8 10 15 is valid, will be interpreted as 1 2 3 5 6 7 8 10 15_.  
* **ROUNDS**  
  Sets for which rounds will be created configs. Each pair (algorithm , round) will have it's own config file. Tag can be empty or nonexistent.  
_Note: Range can be used same as in ALGORITHMS_.  
* **SPECIFIC_ROUNDS**  
   * **ROUNDS algorithm=""**  
       Use this tag if you want to create configs for specific algorithm with other counts of rounds than in **ROUNDS**. For each desired algorithm create new **ROUNDS algorithm=""** tag. You can use dashes here as well. If you have no need for these tags, they don't have to exist. However if you use tag **ROUNDS** you have to also define attribute algortihm, otherwise program will end. If you define algorithm in this tag as well as in **ALGORITHMS**, program will act as if the algorithm was defined only here.  
* **NUM_GENERATION**  
  You can recreate configs for different number of generations. You can specify just single number here. You can also use dashes, but I recommend not to (1000-10000 will create vast amount of configs). Tag can be empty or nonexistent, but then, no configs will be created.  
* **WU_IDENTIFIER**  
  You can specify workunit name prefix here. Can be left empty or nonexistent.  
_Note: Keep in mind that workunit name cannot exceed 63 characters._  
* **CLONES**  
  Sets how many runs of EACirc will be created in single batch. All runs in batch have one config. Use only sigle number here, otherwise program will terminate. Also, this tag must exist and must be set.

Oneclick will generate configs based on the config you provide. In **EACIRC** tag, modified values will be:
* **NOTES**  
  Human-readable description of config.
* **NUM_GENERATIONS**
* **SPECIFIC_PROJECT**
  * **ALGORITHM_1**
  * **ROUNDS_ALG_1**  

The rest of the config will propagate into resulting configs. Specify your preferences before using Oneclick.  

#Script usage
## Upload script (workunit creation)  
Default name of generated script is upload_script.pl. For creation of workunits with default values (such as delay bound or clone limit) run the script, you will be prompted for your BOINC username and password and then workunits will be created. If you want to run script on Windows you will need some Perl distribution. You can get it [here](https://www.perl.org/get.html).  
###Changing default values
You can change default values on BOINC by modifying upload script (sample). Locate value you need to set differently in "create_wu" subroutine, uncomment it and change the value to the one you desire.  
_Example: You want generated wus to have delay bound at 100000 and default value is 288000.  
Locate line #$mech->field('delay_bound' , '288000'); in script and rewrite it into  
$mech->field('delay_bound' , '100000');_

###Possible errors
* **Invalid name/password combination**  
  Check username/password.  
* **WU name already in use. Try manual renaming or deleting old WU.**  
  You can solve this by deleting old workunit on BOINC, renaming conflicting workunit in upload script - find conflicting "create_wu" function call and modify first argument (you will need to change function call in download script also) or run Oneclick again and set unique WU_IDENTIFIER tag (this will add prefix to all generated workunits name).  

##Download script  
If you want to run this script on Windows you will nee

Scripts (upload_script.pl and download_script.pl) will be generated together with config files. They are written in Perl. For default use, just run upload script, you will be prompted for your BOINC username and password and then generated configs will be uploaded to BOINC. Wait for completion (waiting time depends on number of jobs you created) and then download results using download script. You will be again prompted for username and password. Directory results will be created and for every single batch will be created another directory with batch results in it. Process with Oneclick again and you get file with results. to be continued...