To run EACirc, place the configuration file in the same directory as the linked binary and run the binary. Name of the configuration file is specified in the EACirc constants for files (currently _config.xml_). For available command line arguments, see below. 

## Outputs

The program logs notable events, warnings and errors to console and logfile. Results are generated into separate files into this directory. For details see [program files description](Program-files-structure).

The amount of detail and debug info is determined by _EACIRC/OUTPUTS_ directives in the main config file [details here](Configuration-file-\(XML\)). The verbosity levels are described below:
* **1**: TBA
* **1**: TBA
Things to output: more detailed log, more detailed test vectors (default only binary, with rising verbosity level also human readable, histograms, fitness progress, galib scores, ?)

## Command-line arguments
Supported command line parameters for EACirc.
* **-log2file \<filename>**  
  Saves log to a file with given name. If not provided, default name is used (_eacirc.log_). Regardless of the setting, logs are sent also to console (_clog_).
* **-c \<filename>**  
  Load configuration from file provided instead of default config filename (_config.xml_).
* **-test**  
  Run the set of internal self-tests. All following arguments are passed to the testing framework. More details to be found on [page about testing](Testing-EACirc).
  _Note: Enabling logging during testing might be helpful._