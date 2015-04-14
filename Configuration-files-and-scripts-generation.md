As a first step, you need to create your configuration file for Oneclick. Details on how to do this are on this [page](Configuration-file-options).  

After that, you just need to run Oneclick application with arguments **-log2c _(optional)_ -g _path_** where _path_ is actual path to your config. You can use absolute or relative path.  
_Note: Use only "/" as directory separator (on Windows too). Path shouldn't end with separator!_  

In the same directory as executable is will be created directory _configs_ where all newly generated configurations files will be stored. Also _upload_script.pl_ and _download_script.pl_ will be created in directory with executable.
If you don't need to make any changes, you can use scripts right away.