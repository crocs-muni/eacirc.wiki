To run EACirc, place the configuration file _config.xml_ in the same directory as the linked binary and run the binary.

Results are generated into separate files into this directory.

### Command-line arguments
Below are supported command line parameters for EACirc. They may not all be available in all code branches yet.
* **-log**  
Enables logging during computation; logging output is send to terminal (clog).
* **-log2file**  
Enables logging during computation; logging output is send to external file (eacirc.log).  
_note: It is not possible to log to both terminal and file._
* **-staticcircuit**  
Run static tests on circuit. The required tester is specified by the parameter following just after this one (when omitted, list of supported testers is displayed). The tested circuit must be compiled with the application as EAC_circuit.h.
  * **-distinctor**  
  Uses the circuit to distinguish two data streams. The two streams are loaded from files TestData1.txt and TestData2.txt.
* **-evolutionoff**  
Population does not evolve; typically used to test evolved individuals. In this case, population is loaded from EAC_circuit.bin.