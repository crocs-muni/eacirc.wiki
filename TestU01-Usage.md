TestU01 is installed and ready to use on Centaur server. Since most of the batteries in TestU01 supports testing of implemented PRNG but not testing of actual data stream, we had to implement a wrapper that would allow testing of binary files for non-randomness.

## BinaryFileTestU01
**Location:** _/home/eacirc/sw/TestU01/BinaryFileTestU01_  
_Note: Location contains binary, source code of wrapper and scripts mentioned in this section._  

This application implements generator for TestU01, that passes data obtained from given file to specified battery. When end of file is reached, file is rewinded and read from beginning. Application also contains simple command-line interface.  

**[IMPORTANT] Always check how many times was file rewinded. If is this number bigger than total number of tests in used battery, you might want to consider using bigger file. Stream may fail some tests because of this (to single test, rewinded file will appear as two chunks of same data => non-random)**

### Usage
* _**Mandatory arguments:**_
  * **-m \<mode\>** Mode of the statistical battery. Can be "small_crush", "crush", "big_crush", "diehard" or "nist".
  * **-i \<input_file\>** File that will be used as source of binary data.
* _**Optional arguments:**_
  * **-s \<out_suff\>** Sets suffix of output file. If set, output will be saved to file, otherwise console output is used.
  * **-o \<out_dir\>** Specifies in which directory the result file will be saved. Must end with separator "/"! If left empty, the log will be saved in binary's directory.
* _Notes: - use -h or --help to show usage_

### Running binary
Before binary execution, following environment variables must be added, otherwise binary won't work:

    export LD_LIBRARY_PATH=/home/eacirc/sw/tu01-install/lib
    export LIBRARY_PATH=/home/eacirc/sw/tu01-install/lib
    export C_INCLUDE_PATH=/home/eacirc/sw/tu01-install/include    

In location, there is script called run_BinaryFileTestU01.sh that will add these variables and will run BinaryFileTestU01 with arguments that was passed to the script

### Building and making changes in binary
Since TestU01 library is already installed on Centaur (/home/eacirc/sw/install) building this binary is easy. First, make your changes into source files, then add following environment variables.

    export LD_LIBRARY_PATH=/home/eacirc/sw/tu01-install/lib
    export LIBRARY_PATH=/home/eacirc/sw/tu01-install/lib
    export C_INCLUDE_PATH=/home/eacirc/sw/tu01-install/include    

Then compile the binary with additional flags -ltestu01 -lprobdist -lmylib -lm. There is makefile that will do precisely this.

### Batch computation
There is bash script that can be used for testing of multiple binary files at once. Script (_testu01_batch.sh_) is located in _/home/eacirc/sw/TestU01/BinaryFileTestU01_ or _/home/eacirc/src/utils_. This batch will run BinaryFileTestU01 application on any given number of binary files. User have to also specify battery that will be used.

### Usage of batch script
* **./testu01_batch.sh \<battery_mode\> \<binary_file\> [\<binary_file\> ...]**
* **\<battery_mode\>** specifies battery of tests to be used, possible values are "small_crush", "crush", "big_crush", "nist", "diehard"
* **\<binary_file\>** relative or absolute path to one or more binary files

Results of computations will be saved in **OUTPUT_DIRECTORY** and for each binary file, there will be output log with name **\<binary_file\>OUTPUT_LOG_SUFFIX**. Variables **OUTPUT_DIRECTORY** and **OUTPUT_LOG_SUFFIX** are defined inside of the script as follows:

    OUTPUT_DIRECTORY=./TestU01_results/
    OUTPUT_LOG_SUFFIX=_testu01.log    

### Notes
_For additional information see documentation and comments inside source codes._
