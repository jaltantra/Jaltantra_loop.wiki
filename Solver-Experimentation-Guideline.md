# AMPL Solver Experimentation Guideline
An AMPL solver experiment consists of trying out some solver setting and comparing it with the previous solver state to see if there is any improvement. This has to be done iteratively on multiple data files to determine what setting is the most ideal for any model. It consists of the following steps : 

* Step 1 : RUN AMPL PROCESS : <br>
    Go to ampl directory on the server by running the following command : 

        cd /home/deploy/dev_v3/ampl.linux-intel64 

    Now run ampl with following command : 

        ./ampl 

* Step 2 : Provide model file : <br>
    Now in the ampl shell process provide model file path via following command : 

        model <Model File Path>; 

    Eg : model ../Files/Models/m1_basic.R; 

* Step : 3 Provide data file : <br>

        data <Path to data file>;

    Eg : data ../Files/Data/d1.dat;

* Step : 4 Provide solver name : <br>

        option solver “<path to solver binary file>”;

    Eg : option solver “./knitro”;


* Step 5 : Provide solver options you want to try : option <Solver Name>_options "<parameter_name1> =  <value1>  <parameter_name2> =  <value2>";

    Eg : 

        option knitro_options "ms_enable = 1 ms_maxtime=3600 threads =  4";

* Now type 

        solve; 

    If you want the outputed to be redirected to a file you can use $solve > <file_name>; eg : solve > outputfile;

**Notes :** <br>
* If you want to re run for a model or a data file use the `reset;` command <br>
* All the ampl commands can be put in a .run file and then in the ampl shell simply type the following command : $ include <path to run file>; Eg : include ../Files/Runfiles/Baron_1hour.run;
* If you want to disconnect from server after running the ampl session, or ampl session will take a lot of time, you can use screen command.  
    Use : `screen ./ampl; ` <br>
    Run the experiment, <br>
    Then press `ctrl-a + ctrl-d` to detach from this screen. <br>
    Continue screen session by `screen -r`. <br>
    (Refer : https://linuxize.com/post/how-to-use-linux-screen/)  <br>

**Troubleshoot Guide : ** <br>
* If you get error of cant connect to local license manager, it means you are not connected to iitb network. <br>
* If you get error of no license is available or license is being used somewhere else, go to the place which is using ampl license and run 
command `ampl_lic restart` <br>
* Refer : https://dev.ampl.com/help/floating-licenses/installation.html <br>

# GAMS Solver Experimentation Guideline
 If you have not installed the solver then refer to [Install-GAMS-Along-with-the-License](https://github.com/jaltantra/Jaltantra_loop/wiki/Install-GAMS-Along-with-the-License)
* Go to the following directory: `cd /opt/gams/gams42.3_linux_x64_64_sfx/`. <br>
    **Note**: check the version of the gams by going to the following directory: `cd /opt/gams/` and see the name of the file, copy it ans paste it into the above path

* Type: `./gams <file_name.gms> <solver_options>` after this an output file having extension of .lst file will get created 

* You can change the default solver for minlp by typing the following code: `./gamsinst` and make sure you have followed the following path : 
  * Create the license file gamslice.txt in a directory GAMS searches to find a license or use the corresponding GAMS Studio dialog. The license file is nowadays sent via email, with instructions. You can also request a demo license from http://www.gams.com/download .
    * GAMS searches a couple of system wide and user specific[ standard locations ](https://www.gams.com/latest/docs/UG_STANDARD_LOCATIONS.html) for a license file.

  * Change to the GAMS system directory and run the program ./gamsinst. It will prompt you for default solvers to be used for each class of models. If possible, choose solvers you have licensed since unlicensed solvers will only run in demonstration mode. These solver defaults can be changed or overridden by:
    * rerunning ./gamsinst and resetting the default values
    * setting a command line default, e.g., gams trnsport lp=soplex
    * an option statement in the GAMS model, e.g: option lp=soplex;
 
  * Add the GAMS system directory to your path 
  `PATH=$PATH:/opt/gams/gams24.3_linux_x64_64_sfx`


  * To test the installation, log in as a normal user and run a few models from your home directory, but not the GAMS system directory:

  * If you move the GAMS system to another directory, remember to rerun ./gamsinst. It is also good practice to rerun ./gamsinst when you change your license file if this has changed the set of licensed solvers.
    