#Script usage  
Scripts (upload_script.pl and download_script.pl) will be generated together with config files. They are written in Perl. For default use, just run upload script, you will be prompted for your BOINC username and password and then generated configs will be uploaded to BOINC. Wait for completion (waiting time depends on number of jobs you created) and then download results using download script. You will be again prompted for username and password. Directory results will be created and for every single batch will be created another directory with batch results in it.  

## Upload script (workunit creation)  
Default name of generated script is upload_script.pl. For creation of workunits with default values (such as delay bound or clone limit) run the script, you will be prompted for your BOINC username and password and then workunits will be created. If you want to run script on Windows you will need some Perl distribution. You can get it [here](https://www.perl.org/get.html).  
Script creates workunits by completing form on this [page](http://centaur.fi.muni.cz:8000/boinc/labak_management/work/create) so it might need a few moments to complete.  
###Changing default values
You can change default values on BOINC by modifying upload script (sample). Locate value you need to set differently in "create_wu" subroutine, uncomment it and change the value to the one you desire.  
_Example: You want generated wus to have delay bound at 100000 and default value is 288000.  
Locate line #$mech->field('delay_bound' , '288000'); in script and transform it into  
$mech->field('delay_bound' , '100000');_

###Possible errors
* **Invalid name/password combination**  
  Check username/password.  
* **WU name already in use. Try manual renaming or deleting old WU.**  
  You can solve this by deleting old workunit on BOINC, renaming conflicting workunit in upload script - find conflicting "create_wu" function call and modify first argument (you will need to change function call in download script also) or run Oneclick again and set unique WU_IDENTIFIER tag (this will add prefix to all generated workunits name).  

##Download script  
If you want to run this script on Windows you will need some Perl [distribution](https://www.perl.org/get.html). You will be prompted for BOINC username and password and then results will be downloaded from server and stored in default directory. This script will create directory **results** (by default) in directory where script is located. You can change name of this directory by modifying script's global variable **RESULT_DIR**.  Script calls PHP script on server, results from single batch are zipped, downloaded and extracted by script into separate folder.  
PHP can be accessed on adress http://centaur.fi.muni.cz:8000/boinc/labak/dirZip.php and takes two arguments: dir - directory on server, typically a workunit name and count - number of files you want to download => will download first _n_ result files from each workunit in batch. Default is 2 (config and log). 
