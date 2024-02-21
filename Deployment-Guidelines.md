* Go to Index.html
    * Search for "/optimizer"
    * change `/jaltantra_loop/optimizer` to `/jaltantra_loop_dev_v3/optimizer`

* Go to Edit configurations near build sign
    * change the URL to `http://localhost:8090/jaltantra_loop_dev_v3`
    * Go to deployment section and change the application context to `/jaltantra_loop_dev_v3`

* Go to optimizer.java file
    * change the value of SOLVER_ROOT_DIR to `/home/deploy/dev_v3`

* Go to CalculateNetworkCost_JaltantraLauncher.sh file in Jaltantra ode and Scripts
    * change the value of MINICONDA_HOME to `/home/fenil/miniconda3`

* Go to  File -> project structure -> artifacts -> Type -> Web Application archive

* In IntelliJ IDEA, Build > Build Artifacts > Rebuild

* Upload all the Python using the following code, change the path where the JalTantra-Code-and-Scripts are saved: 

    scp -r /home/student_name/Downloads/MTP/JalTantra-Code-and-Scripts/* deploy@10.129.6.131:/home/deploy/dev_v3

* Give execution permission to the Python and Bash scripts on the server

        cd /home/fenil/mtp/
        chmod +x 'CalculateNetworkCost.py' 'CalculateNetworkCost_ExtractResultFromAmplOutput.py' 'CalculateNetworkCost_JaltantraLauncher.sh' 
        'output_table_extractor_baron.sh' 'output_table_extractor_octeract.sh'
* Upload the war file at http://10.129.6.131:8080/manager/html/list (search WAR file to deploy on this page to get to the place to upload the war file)


# Tomcat Permission issue after Deployment
It may be found that, at server tomcat does not have permission to invoke bash.
- might get the error "PID file not generated. Sleeping for 1 second..."
- To solve this you need to enable the permissions for tomcat to invoke bash
- ` sudo chsh -s /bin/bash tomcat `

