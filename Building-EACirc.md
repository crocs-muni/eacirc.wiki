EACirc can be comfortably build in 3 independent ways: using MS Visual Studio, using QT Creator or using GNU Make. If using other methods, please make sure to add _EACirc/_ _EACirc/galib/_ and _EACirc/tinyXML/_ to includepath.

The project consists of several parts, the **EACirc** framwork and several supporting programs and scripts. For more info on supporting tools, see section [Supporting tools, scripts, related works](Home#supporting-tools-scripts-related-works).

EACirc is self-version aware: to ease experiment replication, hash of the current git commit is build in the binary. The commit information is saved in file _Version.h_ and updated in pre-build step. This pre-build script is provided for both linux (bash) and Windows environment (batch). To run correctly, pre-build script must have access to command line git in source code directory.

_Note: EACirc is mixing plain C and C++ source files (C files included by typical extern "C" method). Beware if you are using some other building system, since problems in linking may occur because of this._

## MS Visual Studio:

Load the solution file -- Visual studio 2012 or higher required. Check custom build steps (batch scripts should be used).

## QT Creator:

Minimal requirements: gcc-4.7+/MinGW-4.7+/clang-3.4+

Load the QTProject file provided with the code. 

_Note: The "run in terminal" option must be disabled in some configurations (especially when debugging)._

For running comfortably from within the Qt Creator, separate run folder can be used and custom build and clean steps set to handle config.xml, see below for examples.

### Windows:  
* set project build directory to ./build (both debug and release, ignore warning)  
* in project run settings edit the working directory to %{buildDir}/../run  
* in project run settings set arguments to -log  
* custom buils steps:  
  * before qmake: scripts/pre-build.bat (command) in %{sourceDir} (working dir)  
  * after make: scripts/post-build.bat (command) with "release" or "debug" as argument (according to build) in %{sourceDir} (working dir)  
* custom clean step: scripts/clean-results.bat (command) in %{sourceDir} (working dir)

### Linux (tested on Qt Creator 2.8.0):  
* set project build directory to ./build/debug (and ./build/release for release version, ignore warning)
* in project run settings edit the working directory to '%{buildDir}/../../run'  
* in project run settings set arguments to '-log'  
* custom buils steps:  
  * before qmake: bash (command) scripts/pre-build.sh (arguments) in %{sourceDir} (working dir)
  * after make: bash (command) scripts/post-build.sh (arguments) in %{sourceDir} (working dir)
  * after that: cp (command) EACirc ../../run/ (arguments) in %{buildDir}/../../run (working dir)  
* custom clean step: 
  * bash (command) scripts/clean-results.sh (arguments) in %{sourceDir} (working dir)
    
## GNU Make

Minimal requirements: gcc-4.7+/MinGW-4.7+/clang-3.4+

EACirc makefile can be used on both UNIX and Windows platforms. Variables 'CC' and 'CXX' must be properly set. Multiple targets provided, most notable listed below, see makefile for details.

Build process is run using 'make -f EACirc.makefile', testing iniciated by 'make -f EACirc.makefile test'.

* **all**          (builds libraries and EACirc)
* **cleanall**     (cleans the build and RUN RESULTS)
* **test**         (runs self tests)

## Build scripts

There are 3 script files used during the build/clean process. All are provided for both UNIX (bash) and Windows (batch) and are located in folder 'scripts'.

* **pre-build**      (checks git availability and updates commit hash in 'Version.h')
* **post-build**     (copies the linked binary and configuration to run directory)
* **clean-results**  (removes result files from run folder) 

## Notes on static linking and XP deployment

#### MS Visual Studio 2012

For static linking, set _/MT_ (multi-threaded) linking in _Project Properties > Configuration Properties > C/C++ > Code Generation > Runtime Library_. For dynamic linking, set _/MD_ (multi-threaded DLL).

To target the application on XP machines, download VS2012 update1 and set comatible platform toolset in _Project Properties > Configuration Properties > General > Platform Toolset_. Info about XP deployment:
> The C++ runtime and libraries that accompany Visual Studio 2012 contain dependencies on several Windows API functions that exist only on Windows Vista and higher versions of the OS.  This means that applications built with Visual Studio 2012's C++ compiler will fail to load and execute on Windows XP.
(quotation from [this MSDN blog post](http://blogs.msdn.com/b/vcblog/archive/2012/06/15/10320645.aspx))

#### MinGW
Unfortunately, MinGW does not support static linking, as it depends on MSVCRT.dll (Microsoft Visual C Runtime Library). To run MinGW build on other machines, provide library _libgcc_s_dw2-1.dll_ with the binary executable.

#### GCC
For static linking, just use flag _-static_ (or flags _-static -static-libgcc -static-libstdc++_). If using QtCreator, add _LFLAGS += -static -static-libgcc -static-libstdc++_ do project file.