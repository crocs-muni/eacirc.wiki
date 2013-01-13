To run EACirc, place the configuration file in the same directory as the linked binary and run the binary. Name of the configuration file is specifies in the EACirc constants for files (currently _config.xml_). For available command line arguments, see below. 

Results are generated into separate files into this directory. For details see [score files description](wiki/Score-files) and [circuit files description](wiki/Circuit-files).

### Command-line arguments
Supported command line parameters for EACirc. They may not all be available in all code branches yet.
* **-log**  
  Enables logging during computation; logging output is send to terminal (clog).
* **-log2file**  
  Enables logging during computation; logging output is send to external file (currently _eacirc.log_).  
  _Note: It is not possible to log to both terminal and file._
* **-staticcircuit**  
  Run static tests on circuit. The required tester is specified by the parameter following just after this one (when omitted, list of supported testers is displayed). The tested circuit must be compiled with the application as EAC_circuit.h.
  * **-distinctor**  
  Uses the circuit to distinguish two data streams. The two streams are loaded from files TestData1.txt and TestData2.txt.
* **-test**  
  Run the set of internal self-tests. All following arguments are passed to the testing framework. Run with _-test -h_ for details.  
  _Note: Enabling logging during testing might be helpful._