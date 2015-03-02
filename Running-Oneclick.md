When you have Oneclick built to your liking you can proceed to creating work using it.

Oneclick run composes of four steps.  
  * 1. Generation of configuration files for EACirc  
  * 2. Creation of workunits on BOINC server (uploading configuration files to server)  
  * 3. Downloading results from BOINC  
  * 4. Result processing  

To start it you will need configuration file or directory with results to be processed.

##Command-line arguments
Binary takes two or three arguments (whether you want to see log in console or not)
* **-log2c [Optional]**  
Enables logging to console during executable's run. If left empty or other keyword is used, log will be stored only in         default file _oneclick.log_.
* **-g or -p**  
Sets mode for Oneclick. Use **-g** when generating configuration files and upload/download scripts (steps 1.-3.) or **-p** for result processing (after downloading results from BOINC).
* **1 or 2 [Optional]**  
When mode is set as result processing (**-p**), type of result processing can be specified. At the moment only two (**1** and **2**) post-processors are implemented, but there can be additions over time. If you omit this argument, **1** will be set by default. For more information about post-processors, see page [Results processing](Results-processing)
* **path**  
Path to either configuration file (when **-g** is set as mode) or to directory with downloaded results (**-p**).  