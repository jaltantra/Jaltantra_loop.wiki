* Reference link can be found at : https://dev.ampl.com/ampl/install.html#linux
* Make sure you are connected to the IIT-B network as the license is installed on the server and the client needs to be on the same network as the server for the license manager to verify the client license. 
* ampl.linux-intel64 folder is already present in the Jaltantra-Code-and-Scripts folder which is obtained via github cloning. 
* Delete the ampl.netlic file present inside the folder.
* Now run the following commands on the terminal inside ampl.linux-intel64 folder.

        $(pwd)/ampl_lic
    
* - Note that $ is also part of the command. 

        ./ampl_lic status
        ./ampl_lic netstatus
        ./ampl

* Now your AMPL program should start running in your terminal. 


* if knitro and other solver are not running 
 download ampl from
 https://drive.google.com/file/d/1UUB_6uruiiYYp5aR9PmC43BclL6G4vdd/view?usp=sharing

and replace in Jaltantra-Code-Scripts folder


## If license is not working 
- make sure server ampl directory have the file 'ampl.netlic' file
- If its not there check for '2022-03-*ampl.netlic' and rename it to 'ampl.netlic' in the server
- You need to do this settings in the server machine not local machine
- No need of 'ampl.netlic' in local machine
