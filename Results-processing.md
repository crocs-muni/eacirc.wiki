After you have downloaded all results from server, you can process them.  

Run Oneclick executable with arguments **-log2c _(optional)_ -p _path_** where _path_ is path to directory with directories with batch results. Execution can take some time but should not be longer than 1 hour (for large amount of workunits).    

Application will check consistency of configuration files for each batch, if all configs won't be same, that batch will be ignored and won't be processed. You will be informed about this in logs.  

Application will look for errors and warnings in logs. If error is found, this is logged and result from log file is not counted in. If warning is found, result is still processed. After that, results are processed using post-processor specified in command liine arguments (or default one).  

## Implemented post-processors  
For details on implementation of new post-processor see comments in source code (especially file _PostProcessor.h_). For more information about EACirc Evaluators, refer [here](Evaluators).  
### p - values post-processor (1)  
Only logs are processed. File with p-values extracted from logs is created for each batch. File is stored in directory with batch results (_pValues.txt_). Another file is created for all batches, on each line is stored ratio of uniform workunits in single batch (_processed_results.txt_).  
_Note: This is default post-processor, will be used if not specified otherwise in command-line arguments. Is compatible with EACirc Categories Evaluator (26)._

### Averages post-processor (2)  
Only logs are processed. File with averages extracted from logs is created for each batch. File is stored in directory with batch results (_averages.txt_). Another file is created for all batches, on each line is stored average of all averages in single batch (_processed_results.txt_).  
_Note: This is post-processor for old EACirc Top Bit evaluator (25). Implemented for backwards compatibility_