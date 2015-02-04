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