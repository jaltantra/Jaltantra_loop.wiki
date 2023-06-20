* Press **`ctrl+shift+a`** in pycharm and write settings and open settings window.
* Go to project section and under the python interpreter section click on Add Interpreter.
* Select **_`Add local Interpreter`_** from drop down (refer below image).<br>
  ![Screenshot from 2023-05-29 15-10-37](https://github.com/manaljain6667/JalTantra-Website/assets/37910424/a0af5c5a-ae4f-4bf3-9666-2524402da152)
 
* Go to conda environment section. 
* Select the existing environment radio button and select xyz (like dev in the above image) environment (created in earlier steps) from the drop down menu.

**Configuration changes in CalculateNetworkCost_JaltantraLauncher.sh:**

* Open the JalTantra-Code-and-Scripts -> CalculateNetworkCost_JaltantraLauncher.sh
* In this file go to this line _**MINICONDA_HOME='/home/manal/miniconda3'**_ by using _**ctrl+f **_and searching for _**MINICONDA_HOME**_.
* Now change the value of _**MINICONDA_HOME **_to the location where miniconda is installed in your system.