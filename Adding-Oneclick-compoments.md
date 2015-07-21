# Adding new EACirc project
Follow instructions bellow if you wish to add support for new EACirc project.

## Currently implemented projects
*  **eStream**  
*  **SHA-3**  
*  **CAESAR**

_Note: Add project name here if you implement support for it. Thank you._

## Implementing new project  
When you need implement support for new project in Oneclick you will need to add project related constants and make small changes in one method.

### Prerequisities  
*  New project has defined project constant defined in file _EACconstants.h_. Constant have to be integer, is used in configuration files as project setting.  
*  New project provides toString function that takes constant of algorithm and returns human-readable name of the algorithm.

### Changes in code
Into file _OneclickConstants.h_, in section Project specific constants, add project related constants. Namely you need to add constant with human-readable name of the project, path to project's algorithm setting in EACirc configuration file and path to project's rounds setting in EACirc configuration file.  

Then you need to add case for project into method setAlgorithmSpecifics located in _OneclickConstants.cpp_. Added part of the code should set given variables: projectName and algorithmName. Code after CASE clause sets algorithm constant and rounds in given DOM object. Algorithm and rounds settings are specific for every project, paths to these settings are obtained through methods getProjectAlgorithmPath and getProjectRoundPath in _OneclickConstants.cpp_. When adding new project, modify these methods too. 

See comments and documentation in source code for further instructions. There are already three implemented projects, let yourself be inspired by them :)

# Adding BOINC application constant
Change this if BOINC application constants change, or more applications are needed.

### Constants
Add three constants for new application into _OneclickConstants.h_, in section BOINC Project IDs.
*  **BOINC_PROJECT_ID**  
ID of application used on BOINC.
*  **BOINC_PROJECT_NAME**  
Full name of application used in Oneclick configuration file.  
*  **BOINC_PROJECT_SHORT**  
Short name of application. This will be used in workunit names so it has to be as short as possible.  

### Methods  
You'll need to add IF clause into method getBoincProjectID and case into method getBoincProjectShort. Both methods are in _OneclickConstants.cpp_. Further instructions are in documentation of methods. Three applications are defined at the moment, make your changes analogically.

# Adding custom post-processor  
See page [result processing](Results-processing) and documentation in code.