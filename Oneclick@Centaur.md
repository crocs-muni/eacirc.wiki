# Processing results

In case you don't need the results on your computer, you can process them directly on Centaur. Oneclick binary is located in directory **/home/eacirc/oneclick**. Usage is same as when processing any downloaded results.

_Note: It is advised to copy workunit directories with results you wish to process into separate directory first (e.g. /home/eacirc/oneclick/results). You can't process single workunit directory with Oneclick since it will cause invalid run of application. Also, it is not recommended to process whole server result directory as it can take non-trivial time to complete (based on number of workunits currently stored on server)_

# Updating the binary  

Due to Centaur not having high enough version of GCC (at least version 4.9.1 is needed), binary can't be built directly on server. However, it is possible to build static linked executable on another Linux machine with proper GCC and then use it on the server. When building binary, follow usual steps and use additional GCC flags **-static -static-libgcc -static-libstdc++**

_Tested on: Ubuntu 14.04 64-bit, GCC 4.9.1, CMake 3.0.2_