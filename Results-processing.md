After you have downloaded all results from server, you can process them.  

Run Oneclick executable with arguments **-log2c _(optional)_ -p _path_** where _path_ is path to directory with directories with batch results. Execution can take some time but should not be longer than 1 hour (for large amount of workunits).    

Application will check consistency of configuration files for each batch, if all configs won't be same, that batch will be ignored and won't be processed. You will be informed about this in logs.  

Application will look for errors and warnings in logs. If error is found, this is logged and result from log file is not counted in. If warning is found, result is still processed.  

Application will then create a _processed_results.txt_ file. In this file, each batch is on one line along with ratio of batch's workunits that resulted as _uniform_.  
Error _"no valid logs"_ can be obtained in result file. In batch directory were no logs without errors.  