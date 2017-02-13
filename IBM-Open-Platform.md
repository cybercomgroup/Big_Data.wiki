# Install

**Note that most of these instructions come from [here](http://www.ibm.com/support/knowledgecenter/en/SSPT3X_4.2.0/com.ibm.swg.im.infosphere.biginsights.install.doc/doc/installing_icnav.html), there are some modifications to simplify the steps.**

## Requirements
* Red Hat Enterprise Linux 7.2 (RHEL)
* IBM Open Platform 4.0.0.0
* USB Memory Stick

## Steps
1. Log in to your Linux cluster as root, or as a user with root privileges.

2. Ensure that the nc package is installed on all nodes.
    ``` Shell
    yum install -y nc
    ``` 
If you installed the Basic Server option on your server, the nc package might not be installed, which might result in the failure on data nodes of the IBM Open Platform with Apache Hadoop.

3. Locate the RPM file, such as iop-4.1.0.0-1.el6.x86_64.rpm, that you downloaded from the download site. Run the following command to install the ambari.repo file into /etc/yum.repos.d in RHEL operating systems. 
    ``` Shell
    yum install iop-4.1.0.0-1.<version>.<platform>.rpm
    ```

4. Clean the yum cache on each node so that the right packages from the remote repository are seen by your local yum.
    ``` Shell
    yum clean all
    ```

5. Install the Ambari server on the intended management node, using the following command: `yum install ambari-server` Accept the install defaults.

6. Set up the Ambari server: a.Run the following command: `sudo ambari-server setup` A Java JDK is installed as part of the Ambari server setup. However, the Ambari server setup also allows you to reuse an existing JDK. The command is: `sudo ambari-server setup -j /full/path/to/JDK` The JDK path set by the -j parameter must be the same on each node in the cluster. For a list of the currently supported JDK versions, see Upgrading the Java (JDK) version.
Tip: You might need to reboot your nodes if you see a message that SELinux is still enabled.

7. Start the Ambari server, using the following command.
    ``` Shell
    sudo ambari-server start
    ```

8. If the Ambari server had been installed on your node previously, the node may contain old cluster information. Reset the Ambari server to clean up its cluster information in the database, using the following commands.
    ``` Shell
    sudo ambari-server stop
    sudo ambari-server reset
    sudo ambari-server start
    ```

9. Access the Ambari web user interface from a web browser by using the server name (the fully qualified domain name) on which you installed the software, and port 8080. For example, enter abc.com:8080.  
Note: You can use any available port other than 8080 that will allow you to connect to the Ambari server. In some networks, port 8080 is already in use. To use another port, do the following:
    1. Edit the ambari.properties file.
    ``` Shell 
    vi /etc/ambari-server/conf/ambari.properties
    ``` 
    2. Add a line in the file to select another port.
    ``` Shell 
    client.api.port=8081
    ```
    3. Save the file and restart the Ambari server.
    ``` Shell
    sudo ambari-server restart
    ```

10. Log in to the Ambari server (http://<server-name>:8080) with the default username and password: admin/admin. 
The default username and password is required only for the first login. You can configure users and groups after the first login to the Ambari web interface. The port 8080 is the default. If you changed the default port in the previous step, use the modified port number.

11. On the Welcome page, click Launch Install Wizard.

12. On the Get Started page, enter a name for the cluster you want to create. The name cannot contain blank spaces or special characters. Click Next. 



# Tools

## Ambari

### Hive View
The easiest way to run Hive queries without having to SSH into the master server. One thing to note is
that the signed in user in Ambari needs to have the proper permissions for the HDFS file beign accessed.
This is a very useful tool together with the File View for testing purposes. It may not be ideal when
running larger more complex jobs that need to be automated, but it is ideal to get quick results.

### File View
Used to browser the HDFS file system, and also has the possiblity to both upload and view files. Pretty
self explanatory, as it only offers a file view GUI as an alternative to the shell.

# Common Problems


