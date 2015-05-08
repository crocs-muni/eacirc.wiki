After you have downloaded all results from server, you can process them.  

Run Oneclick executable with arguments **-p _post-processor_ _path_** where _post-processor_ indicates which post-processor should be used (**1** is default) and _path_ is path to directory with directories with batch results. Execution can take some time but should not be longer than 1 hour (for large amount of workunits).    

Application will check consistency of configuration files for each batch, if all configs won't be same, that batch will be ignored and won't be processed. You will be informed about this in logs.  

Application will look for errors and warnings in logs. If error is found, this is logged and result from log file is not counted in. If warning is found, result is still processed. After that, results are processed using post-processor specified in command liine arguments (or default one).  

## Implemented post-processors  
For more information about EACirc Evaluators, refer [here](Evaluators).  
### p - values post-processor (1)  
Implemented in file _PValuePostPr.h_. Only logs are processed. File with p-values extracted from logs is created for each batch. File is stored in directory with batch results (_pValues.txt_). Another file is created for all batches, on each line is stored ratio of uniform workunits in single batch (_processed_results.txt_).  
_Note: This is default post-processor, will be used if not specified otherwise in command-line arguments. Is compatible with EACirc Categories Evaluator (26)._

### Averages post-processor (2)  
Implemented in file _AvgValPostPr.h_. Only logs are processed. File with averages extracted from logs is created for each batch. File is stored in directory with batch results (_averages.txt_). Another file is created for all batches, on each line is stored average of all averages in single batch (_processed_results.txt_).  
_Note: This is post-processor for old EACirc Top Bit evaluator (25). Implemented for backwards compatibility_

## Custom post-processor  
Detailed interface documentation can be found in file _PostProcessor.h_.  
If you implement new post-processor (later just PP), add it's constant into file _OneclickConstants.h_ into section **Constants of post processors**. After that, add case for this constant to method initPProcessor (file _ResultProcessor.h_).  

 By default, results from each workunit are stored in one directory (named after workunit's index in batch) and all directories with results from workunits from single batch are stored in batch directory. ResultProcessor processes batch directory, find all logs and configs within it and then each log is checked for errors. If any errors are found, directory won't be processed. Also, if inconsistencies are found in configs in batch (e.g. all configs are not the same), this batch directory won't be processed at all.    

_Here is overview of how are methods of interface called from ResultProcessor._  
* **bool process(std::string path)**  
This method is called once for every log that is found inside batch directory (if there are errors in log, this method is not called). Path argument is path to the directory in which the log is located. In this method, you can iterate over files inside this directory and use/store results from them. Typically, for every WU that is in batch this method is called. Return value is bool and should indicate if results of WU are valid. If _false_ is returned, directory is logged as invalid and results from it should not be taken into global results.  

* **void calculateBatchResults()**  
This method is called at the end of every batch directory. You should store results from batch you processed and clear attributes of PP. New _process_ calls will be made, but for another batch.  
* **saveResults()**  
This is called at the end of result processing. No more batches are left, you should save results into result file(s). After this, no more methods will be called on this PP.
