To run EACirc, place the configuration file in the same directory as the linked binary and run the binary. Name of the configuration file is specified in the EACirc constants for files (currently _config.xml_). For available command line arguments, see below. 

The program logs notable events, warnings and errors to console and logfile. Results are generated into separate files into this directory. For details see [program files description](Program-files-structure).

### Command-line arguments
Supported command line parameters for EACirc.
* **-log2file \<filename>**  
  Saves log to a file with given name. If not provided, default name is used (_eacirc.log_). Regardless of the setting, logs are sent also to console (_clog_).
* **-c \<filename>**  
  Load configuration from file provided instead of default config filename (_config.xml_).
* **-test**  
  Run the set of internal self-tests. All following arguments are passed to the testing framework. More details to be found on [page about testing](Testing-EACirc).
  _Note: Enabling logging during testing might be helpful._

### Outputs

TBA