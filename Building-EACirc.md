EACirc can be comfortably build using CMake ([cmake.org](http://www.cmake.org)) on Linux and Windows. The minimal supported version of CMake is 3.0.2.

The EACirc framework consists of core files, [projects](Home#Project-specific-docementation), [3rd party libs](Third-party-libraries) and a supporting program called oneclick. For more info on supporting tools, see section [Supporting tools, scripts, related works](Home#supporting-tools-scripts-related-works).

EACirc is self-version aware: to ease experiment replication, hash of the current git commit is build in the binary. The commit information is saved in file _Version.h_ and updated during generation of CMake files. To successfully configure, generate and build the EACirc project the git tools are required and git must be found by CMake (on Windows, this means having git in the system PATH!).

_Note: EACirc is mixing plain C and C++ source files (C files included by typical extern "C" method). Beware if you are using some other building system, since problems in linking may occur because of this._

## CMake

If you are not familiar with basic workflow and usage of CMake please read the [CMake Wiki](http://www.cmake.org/Wiki/CMake).

To set debug or release mode for build please use standard CMake macro for it, ie. in terminal use `cmake -DCMAKE_BUILD_TYPE=Release <source_dir>` or `cmake -DCMAKE_BUILD_TYPE=Debug <source_dir>`.

By default all targets builds (3rd party libs, EACirc, all projects, Oneclick). If you don't want or don't need to build any project or Oneclick there is a CMake option for it called `BUILD_<TARGET>`, ie. `BUILD_CAESAR`, `BUILD_SHA3`, `BUILD_ESTREAM`, `BUILD_ONECLICK`. You can turn on/off this option in cmake-gui or ccmake during configuration.

The EACirc output files are build to the `run directory` along with their configuration files, ie `<build_dir>/run`. Oneclick is build into `oneclick run directory`, ie `<build_dir>/oneclick/run`.

The `test` target runs EACirc binary in the run directory as `./eacirc -test` but does not preserve output. To view and preserve output from tests run `check` target instead.

## Building example

You can build EACirc on Linux using cmake with the following sequence in the root project directory:
> $ mkdir build && cd build  
> $ ccmake ..  
>   (configure, alter settings as desired, generate)  
> $ make

You can use Cmake GUI (or CLI version called ccmake) to configure the project before the build if you feel uncomfortable with the command line. 

For development in some IDE (e.g. MS Visual Studio, Qt Creator, ...), use Cmake GUI to configure the project (select your IDE version). Cmake then automatically generates appropriate project files for you.

Some useful notes:
* Qt Creator on CMake uses CodeBlocks project files (.cbp). You can generate it when loading the CMake to Qt Creator and reconfigure it by ccmake later, as desired.
* MS Visual Studio supports multiple build types (e.g. Debug+Release), while in other IDEs (e.g. Qt Creator) you need to have a separate build folder for each type.
* As a back-end low-level build system, you can use [ninja-build](https://martine.github.io/ninja/) instead of GNU Make. It automatically runs in parallel and builds the project faster. Just use a different generator for cmake/ccmake (in linux, provide the arguments `-G Ninja`).

## Supported compilers
* gcc-4.9+
* clang-3.4+ (clang-3.5+ for building Oneclick)
* msvc12 (Microsoft Visual Studio 2013)
* almost any with good c++11 support

## Building CUDA
See [[CUDA-support]].

## Microsoft Visual Studio notes
Change working directory of eacirc and oneclick targets to target directory for all configurations
Select eacirc target. Go to `Project->Properties->Debugging`, change `Configuration` to `All Configurations`. Set `Working Directory` to `$(TargetDir)`. For oneclick target do the same.

Getting the OpenSSL to link can be quite involved, check the tutorials at [P-NAND-Q](http://p-nand-q.com/programming/windows/building_openssl_with_visual_studio_2013.html). In short, download the build OpenSSL archive and add the root installation directory to PATH (e.g. add `C:\dev\openssl-1.0.1o-64bit-release-vs2013\`).

## Target dependency graph
![Dependencies](https://github.com/crocs-muni/EACirc/wiki/img/build-dependency.png)