**To uninstall tomcat incase of improper installation or some problem follow these commands  :**

    sudo rm -rf /opt/tomcat/

**Install locate if not installed**

Type the following command

    locate tomcat and type the following commands

**Below commands are used to remove all the directories containing tomcat**

    sudo rm -rf /etc/systemd/system/multi-user.target.wants/tomcat.service
    sudo rm -rf /etc/systemd/system/tomcat.service
    sudo rm -rf /opt/tomcat/
    sudo rm -rf /etc/tomcat9

**Ignore the errors and warnings for the below lines**

    Sudo systemctl stop tomcat
    Sudo systemctl disable tomcat
    Service tomcat stop
