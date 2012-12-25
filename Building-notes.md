This page describes general requirements for EACirc and some useful notes about building the application in different modes and IDEs.

## General requirements

include directories required by the project: EACirc EACirc/galib EACirc/tinyXML

GCC: To eliminate warnings from libraried GAlib and tinyXML, the corresponding directories may be included as system headers using option _-isystem_ (this also applies to any MinGW based IDEs)

## Static linking

### Visual Studio 2012
* set _/MT_ (multi-threaded) linking instead of _/MD_ (multi-threaded DLL)  
* setting in project properties > configuration properties > C/C++ > Code Generation > Runtime Library

Note about XP deplyment of programes compiled in VS2012:

> The C++ runtime and libraries that accompany Visual Studio 2012 contain dependencies on several Windows API functions that exist only on Windows Vista and higher versions of the OS.  This means that applications built with Visual Studio 2012’s C++ compiler will fail to load and execute on Windows XP.
(quotation from [this MSDN blog post](http://blogs.msdn.com/b/vcblog/archive/2012/06/15/10320645.aspx))

To target the application on XP machines, download VS2012 update1 and set comatible platform toolset in project properties > configuration properties > general > platform toolset

### MinGW

Unfortunately, MinGW does not support static linking, as it depends on MSVCRT.dll (Microsoft Visual C Runtime Library).

### GCC

Just use flag _-static_ (or flags _-static -static-libgcc -static-libstdc++_)

If using QtCreator, use LFLAGS += -static -static-libgcc -static-libstdc++
