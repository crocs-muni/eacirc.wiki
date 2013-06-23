EACirc can be comfortably build in 3 independent ways: using MS Visual Studio, using QT Creator or using GNU Make. If using other methods, please make sure to add _EACirc/_ _EACirc/galib/_ and _EACirc/tinyXML/_ to includepath.

The project consists of several parts, most notably the **EACirc** framwork and static **Checher**. These part can be built independently. For more info on supporting tools, see section [Supporting tools, scripts, related works](Home#supporting-tools-scripts-related-works).

_Note: EACirc is mixing plain C and C++ source files (C files included by typical extern "C" method). Beware if you are using some other building system, since problems in linking may occur because of this._

## MS Visual Studio:

Load the solution file -- Visual studio 2012 or higher required. Older versions not tested. Solution contains several projects over the same set of source files, these project can however be build independently of one another.

## QT Creator:

G++-4.7 or higher required (or equivalent, e.g. MinGW-4.7 or higher). Load the QTProject file provided with the code. There are multiple project files - one for each tool. If you want to link libraries (GAlib and tinyXML) externally, see instructions provided in the project file. To run the application, config.xml must be present in the running folder (determined by setting in Projects > Run Settings > Run > Working directory)
_Note: The "run in terminal" option must be disabled in some configurations (especially when debugging)._

For running comfortably from within the Qt Creator, separate run folder can be used and custom build and clean steps set to handle config.xml, see below for examples.

### Windows:  
* set project build directory to ./build (both debug and release, ignore warning)  
* in project run settings edit the working directory (e.g. to "%{buildDir}/../run")  
* create 3 batch files in build directory (e.g. post-build-debug.bat, post-build-release.bat and post-clean.bat) with this contents  
* post-build-debug.bat (post-build-release.bat analogically):  
  copy .\EACirc\config.xml .\run\config.xml  
  copy .\build\debug\EACirc.exe .\run\EACirc.exe
* post-clean.bat: cd .\run && del *.txt *.dot *.bin *.c *.log *.xml *.2 *.cat
* add cutom build step: post-build.bat (command) in %{sourceDir} (working dir)   
* custom clean step: post-clean.bat (command) in %{sourceDir} (working dir)

### Linux:  
* set project build directory to ./build (both debug and release, ignore warning)
* in project run settings edit the working directory (e.g. to "%{buildDir}/../run")  
* add cutom build step: cp (command) ../EACirc/config.xml config.xml (arguments) in %{buildDir}/../run (working dir)  
* if planning to run from cli, add cutom build step: cp (command) EACirc %{buildDir}/run (arguments) in %{buildDir} (working dir)  
* custom clean step: rm (command) -f *.txt *.dot *.bin *.c *.log *.xml *.2 *.cat (arguments) in %{buildDir}/../run (working dir)
    
## GNU Make

EACirc makefile can be used on UNIX platforms only (due to shell commands and paths format), however libraries GAlib and tinyXML can be build on other platforms using equivalent of make (e.g. mingw32-make). Details provided in the makefiles.

EACirc requires G++-4.7 or higher. Before running 'make -f EACirc.makefile <target>' check the settings at the top of the 'EACirc.makefile'.  
There are several targets for make:

* **all**          (builds libraries, EACirc, static checker)
* **libs**         (builds both GAlib and tinyXML libraries)
* **main**         (builds and links the main EACirc framework - libraries need to be built before!)
* **checker**      (builds static checker)
* **cleanall**     (cleans the previous build - run results, libraries, EACirc framework and static checker)
* **cleanresults** (cleans the results from the previous run)
* **cleanlibs**    (cleans both GAlib and tinyXML libraries)
* **cleanmain**    (cleans the previous build, main EACirc framework application only)
* **cleanchecker** (cleans the previous build, static checker only)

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