* Obtain the GAMS distribution file, which is available from http://www.gams.com/latest , in one large self-extracting zip archive with a _sfx.exe file extension, e.g., linux_x64_64_sfx.exe on a Linux 64bit system. Check that it has the execute permission set. 
  * If you are not sure how to do this, just type in the command, e.g.,
    `chmod 755 linux_x64_64_sfx.exe`.

* Watch https://www.youtube.com/watch?v=nrJD45C79vI&ab_channel=GAMSLessons   this video to download and install gams using terminal 

* If want to buy the license: https://www.gams.com/buy_gams/ 

* Buy the commercial license, by following the below steps:
    * Contact our sales team at [community@gams.com](mailto:community@gams.com) to request a community license, and provide the following information:

            Your first and last name
            Institutional email address (e.g. ".edu")
            Name of the University
            Your department
            Your position (e.g. PhD-student, lecturer, etc.)
		
**OR**

Reference : https://www.gams.com/latest/docs/UG_UNIX_INSTALL.html

* Choose a location where you want to create the GAMS system directory (the GAMS system directory is the directory where the GAMS system files should reside). At this location the GAMS installer will create a subdirectory with a name that indicates the distribution of GAMS you are installing. 
  * For example, if you are installing the 24.3 distribution in /opt/gams, the installer will create the GAMS system directory /opt/gams/gams24.3_linux_x64_64_sfx. If the directory where you want to install GAMS is not below your home directory, you may need to have root privileges on the machine

* Create the directory that should contain the GAMS system directory, for instance /opt/gams. Change to this directory (cd /opt/gams). Make sure pwd returns the name of this directory correctly.

* Run the distribution file, either from its current location or after transferring it to the directory that should contain the GAMS system directory. By executing the distribution file, the GAMS distribution should be extracted. For example, if you downloaded the distribution file into your home directory, you might execute the following commands:

        mkdir /opt/gams
        cd /opt/gams
        ~/linux_x64_64_sfx.exe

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