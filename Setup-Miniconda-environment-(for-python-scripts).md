(Reference: https://medium.com/featurepreneur/setting-up-miniconda-on-ubuntu-4bf6bece6f9b) 

* **Download the latest shell script**
  * Open your terminal and run the following command (link is also a part of the command)

        sudo wget -c [://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh](https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh)

* **Make the downloaded script executable**
  * Now we should provide the necessary permissions to the downloaded script to make it executable. For this, we use the chmod command.

        sudo chmod +x Miniconda3-latest-Linux-x86_64.sh

* **Run the Miniconda installation script**
  * Then we should run the installation script.

        ./Miniconda3-latest-Linux-x86_64.sh

  * After running the above line, you would get something similar to this
![Screenshot from 2023-05-29 14-55-20](https://github.com/manaljain6667/JalTantra-Website/assets/37910424/0cee47f3-d74c-4e22-a5e7-b28d8b86d541)


  * Press Enter repeatedly until you reach the below line <br>
![Screenshot from 2023-05-29 14-55-30](https://github.com/manaljain6667/JalTantra-Website/assets/37910424/f038be8d-c2a3-48fd-bca4-cced488c13d8)

  * Type yes to continue and press Enter to proceed with the current location.

* **Activate Miniconda**

  * Now close the current terminal window, open a new terminal window and paste the following command

      `conda activate`

  * If you see (base) at the beginning of the command line, then you have successfully installed and activated Miniconda.

* **Create a new environment**
  * By default, the base will be the only environment available. It is not advisable to download anything on base.

       `conda env list `

    paste this to list all the environments 

  * let us create a new environment named xyz and install python 3.9 in it
        `conda create -n xyz python=3.9`
        -n indicates the name for our new environment. 

* **Activate the newly created environment**
  * We can activate env in conda using conda activate followed by the env_name. 

  * paste the following command to activate the newly created environment.

        `conda activate xyz` 
         instead of xyz put the name you have choosen

* **Deactivate** 
  * If you are done with your work and you want to deactivate your environment, enter the below command in your terminal

       `conda deactivate`