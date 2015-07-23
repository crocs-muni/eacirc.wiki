Oneclick generates Perl scripts for creating workunits on BOINC as well as for results download. Here are some general instructions on how to be able to run these scripts. Detailed script specific informations are on pages [Creating workunits on BOINC](Creating-workunits-on-BOINC) or [Downloading results from BOINC](Downloading-results-from-BOINC)

## Windows
For running scripts under Windows system, you will need Perl distribution. Scripts were tested on [ActivePerl 5.20.2](http://www.activestate.com/activeperl/downloads). After installation you can run scripts without further steps. Strawberry Perl was also tested, but scripts perform noticeably slower under it, so I don't recommend using this distribution.

## Linux
This was tested with Ubuntu 14.04. Under Linux system you can use stock Perl that is shipped with the system. Your Perl might be missing some additional packages, easy way to instal them is through following commands:

    sudo apt-get libwww-mechanize-perl
    sudo apt-get libterm-readkey-perl
    sudo apt-get libfile-path-perl