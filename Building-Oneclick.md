## Windows
(Tested on Windows 7) You can use either Microsoft Visual Studio 2013 or QtCreator 5.4 with GCC 4.9 or higher. Project files are present in repository, you can just load them into IDE and build project.

## Linux
(Tested on Ubuntu 14.04) Use QtCreator 5.4 with GCC 4.9 or higher. Loading files and compiling is sufficient.

_Notes:  
You should change your working directory to Oneclick/exec for debugging otherwise application will look for files in wrong directories.  
If you plan to do result processing, build application in Release mode, otherwise <regex> library is horibly slow._