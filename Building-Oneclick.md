Note: It is recommended to build Oneclick using EACirc build system based on CMake. For more details, see [EACirc building notes](../Building-EACirc)

_Note: instructions bellow are no longer in use, project files are no longer part of the repo. Use cmake._

## Windows
(Tested on Windows 7) You can use either Microsoft Visual Studio 2013 or QtCreator 5.4 with GCC 4.9 or higher. Project files are present in repository, you can just load them into IDE and build project.

## Linux
(Tested on Ubuntu 14.04) Use Qt Creator 3.0.1 (part of Qt 5.2.1) with GCC 4.9 or higher. Loading files and compiling is sufficient.

### (Ubuntu) gcc installation  
If you don't have previous version of gcc installed or you don't need to use it anymore, use these commands to get latest version:

    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get update
    sudo apt-get install gcc g++

If you already have older gcc (let's say 4.8) and you want to keep using it for other projects use these commands:

    sudo add-apt-repository ppa:ubuntu-toolchain-r/test
    sudo apt-get update
    sudo apt-get install gcc-4.9 g++-4.9
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.9 60 --slave /usr/bin/g++ g++ /usr/bin/g++-4.9
    sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.8 60 --slave /usr/bin/g++ g++ /usr/bin/g++-4.8

Now you can set default compiler with:

    sudo update-alternatives --config gcc

_Notes:  
You should change your working directory to Oneclick/exec for debugging otherwise application will look for files in wrong directories.  
If you plan to use application for result processing, build application in Release mode, otherwise std::regex library is horibly slow (at least in Visual Studio)._