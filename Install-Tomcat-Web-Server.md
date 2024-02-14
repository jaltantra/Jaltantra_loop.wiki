**Followed this approach**
https://cgtechworld.blogspot.com/2018/07/how-to-install-apache-tomcat-in-ubuntu.html <br>
**Tomcat v9.08**, Ubuntu 20.04 and Java JDK <br>

It has three major Components
* Catalina (Servlet Container)
* Coyote (HTTP connector)
* Jasper (JSP engine)

**Step 1  Install Java** <br>
**Step 2 Create Tomcat User** <br>
**Step 3 Install Tomcat** <br> 
**Step 4 Configure Tomcat** <br>
**Step 5 Manage Credentails** <br>
**Step 6 Start Tomcat** <br>

**Important:** Use tomcat9 only <br>

***

**Step 1 - Install Java by typing the following commands on terminal** <br>

If Java JDK is not available install it. <br>
First, update the package index <br>

      sudo apt-get update

Then install Java JDK <br>

      sudo apt-get install default-jdk

**Step 2 - Create Tomcat User by typing the following commands** <br>

Create new tomcat group <br>

      sudo groupadd tomcat <br> 
Create tomcat user with a home directory where we can install tomcat(/opt/tomcat) <br> 

      sudo useradd -s /bin/false -g groupname -d directory location <br>
      sudo useradd -s /bin/false -g tomcat -d /opt/tomcat tomcat <br>


**Step 3 - Downloading and installing Tomcat 9** <br>

Go to tomcat download page: https://tomcat.apache.org/download-90.cgi (or open it manually on tomcat download page) <br>

Right click on [tar.gz](https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.74/bin/apache-tomcat-9.0.74.tar.gz) ([pgp](https://downloads.apache.org/tomcat/tomcat-9/v9.0.74/bin/apache-tomcat-9.0.74.tar.gz.asc),[ sha512](https://downloads.apache.org/tomcat/tomcat-9/v9.0.74/bin/apache-tomcat-9.0.74.tar.gz.sha512)) under core section and select copy address <br>

Open Terminal and write command the following commands:<br>

    sudo mkdir /opt/tomcat
    wget paste the copied link

Example : wget https://dlcdn.apache.org/tomcat/tomcat-9/v9.0.85/bin/apache-tomcat-9.0.85.tar.gz

    sudo tar xzvf apache-tomcat-9*tar.gz -C /opt/tomcat --strip-components=1

**Step 4 - Configuring tomcat:**

`cd /opt/tomcat`  <br>

`sudo chgrp -R tomcat /opt/tomcat`
 
`sudo chmod -R g+r conf`

`sudo chmod g+x conf`

`sudo chown -R tomcat webapps/ work/ temp/ logs/`

Copy the location obtained from below command output 

`sudo update-java-alternatives -l`

Copy paste the text given below in /etc/systemd/system/tomcat.service <br>

To do this one approach is : <br>

    sudo nano /etc/systemd/system/tomcat.service

Now, copy paste these lines into the file opened by above command

    [Unit]
    Description=Apache Tomcat Web Application Container
    After=network.target

    [Service]
    Type=forking

    Environment=JAVA_HOME=paste the copied path
    Environment=CATALINA_PID=/opt/tomcat/temp/tomcat.pid
    Environment=CATALINA_HOME=/opt/tomcat
    Environment=CATALINA_BASE=/opt/tomcat
    Environment='CATALINA_OPTS=-Xms512M -Xmx1024M -server -XX:+UseParallelGC'
    Environment='JAVA_OPTS=-Djava.awt.headless=true -Djava.security.egd=file:/dev/./urandom'

    ExecStart=/opt/tomcat/bin/startup.sh
    ExecStop=/opt/tomcat/bin/shutdown.sh

    User=tomcat
    Group=tomcat
    UMask=0007
    RestartSec=10
    Restart=always

    [Install]
    WantedBy=multi-user.target

save the file and type these commands

    sudo systemctl daemon-reload
    sudo systemctl start tomcat
    sudo systemctl status tomcat
    sudo ufw allow 8080

**Step 5: Manage credentials**

     sudo nano /opt/tomcat/conf/tomcat-users.xml

Just write the line in bold color between the tomcat-users open and close tags in the tomcat-users.xml

`<tomcat-users . . .>` <br>
**`<user username="admin" password="password"  roles="manager-gui,admin-gui"/>`** <br>
`</tomcat-users>`

save and close

Type the below command to restart the tomcat

    sudo systemctl restart tomcat

Step 6: check if http://localhost:8080/ is opening as shown below
![Screenshot from 2023-05-16 18-00-36](https://github.com/manaljain6667/JalTantra-Website/assets/37910424/79051310-a022-41a1-8516-a49856e7df1b)
