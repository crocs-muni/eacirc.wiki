##Config generation mode (-g)  
Oneclick will generate configuration files into _configs_ directory (by default, you can change this by modifying constant in source code) and log, upload script and download script into directory with Oneclick binary. In case of error, this will be logged into log file and program will end.

##Result processing mode (-p)
Main log will be saved in directory with Oneclick binary, separate logs for each processed batch will be in batch directories. By default, results will be saved into _processed_results.txt_ file. In this file, each batch is represented by one line with human readable description of project, algorithm and number of rounds used, number of jobs processed in batch and result from post-processor (may vary).  
