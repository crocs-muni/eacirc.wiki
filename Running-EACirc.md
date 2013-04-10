To run EACirc, place the configuration file in the same directory as the linked binary and run the binary. Name of the configuration file is specifies in the EACirc constants for files (currently _config.xml_). For available command line arguments, see below. 

Results are generated into separate files into this directory. For details see [score files description](Score-files) and [circuit files description](Circuit-files).

### Command-line arguments
Supported command line parameters for EACirc. They may not all be available in all code branches yet.
* **-log**  
  Enables logging during computation; logging output is send to terminal (clog).
* **-log2file**  
  Enables logging during computation; logging output is send to external file (currently _eacirc.log_).  
  _Note: It is not possible to log to both terminal and file._
* **-c \<filename>**  
  Load configuration from file provided instead of default config filename (_config.xml_).
* **-test**  
  Run the set of internal self-tests. All following arguments are passed to the testing framework. More details to be found on [page about testing](Testing-EACirc).
  _Note: Enabling logging during testing might be helpful._