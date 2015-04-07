Note: It is recommended to build Oneclick using EACirc build system based on CMake. For more details, see [EACirc building notes](../Building-EACirc)

## Windows
(Tested on Windows 7) You can use either Microsoft Visual Studio 2013 or QtCreator 5.4 with GCC 4.9 or higher. Project files are present in repository, you can just load them into IDE and build project.

## Linux
(Tested on Ubuntu 14.04) Use QtCreator 5.4 with GCC 4.9 or higher. Loading files and compiling is sufficient.

_Notes:  
You should change your working directory to Oneclick/exec for debugging otherwise application will look for files in wrong directories.  
If you plan to use application for result processing, build application in Release mode, otherwise std::regex library is horibly slow (at least in Visual Studio)._