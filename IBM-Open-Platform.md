# Ambari
Hadoop components supported by Ambari consists of three layers.

## Core Hadoop
The basic components of Apache Hadoop.

### Hadoop Distributed File System (HDFS)
A special purpose file system that is designed to work the MapReduce engine. It provides high-throughput access to data in a highly distributed environment.

### MapReduce
A framework for performing high volume distributed data processing using the MapReduce programming paradigm.

## Essential Hadoop 
A set of Apache components designed to ease working with Core Hadoop.

### Apache Pig 
A platform for creating higher level data flow programs that can be compiled into sequences of MapReduce programs, using Pig Latin, the platform’s native language.

### Apache Hive
A tool for creating higher level SQL-like queries using HiveQL, the tool’s native language, that can be compiled into sequences of MapReduce programs.

### Apache HCatalog
A metadata abstraction layer that insulates users and scripts from how and where data is physically stored.

### WebHCat
A component that provides a set of REST-like APIs for HCatalog and related Hadoop components. Originally named Templeton.

### Apache HBase
A distributed, column-oriented database that provides the ability to access and manipulate data randomly in the context of the large blocks that make up HDFS.

### Apache ZooKeeper
A centralized tool for providing services to highly distributed systems. ZooKeeper is necessary for HBase installations.

## Utilities
A set of components that allow you to monitor your Hadoop installation and to connect Hadoop with your larger compute environment.

### Apache Oozie 
A server based workflow engine optimized for running workflows that execute Hadoop jobs.

###Ganglia
An Open Source tool for monitoring high-performance computing systems.

### Nagios
An Open Source tool for monitoring systems, services, and networks.

#### Apache Sqoop
A component that provides a mechanism for moving data between Hadoop and external structured data stores. Can be integrated with Oozie workflows.

| Function | Description |
| ------------- | ------------- |
| codegen | Generate code to interact with database records |
| create-hive-table | Import a table definition into Hive |
| eval | Evaluate a SQL statement and display the results |
| export | Export an HDFS directory to a database table |
| help | List available commands |
| import | Import a table from a database to HDFS |
| import-all-tables | Import tables from a database to HDFS |
| list-databases | List available databases on a server |
| list-tables | List available tables in a database |
| version | Display version information |

##Ambari Views
Here you can create views for the different applications installed on the ambari server, for example you can create a view for browsing the HDFS or a simple query manager for HQL

### Hive View
The easiest way to run Hive queries without having to SSH into the master server. One thing to note is
that the signed in user in Ambari needs to have the proper permissions for the HDFS file beign accessed.
This is a very useful tool together with the File View for testing purposes. It may not be ideal when
running larger more complex jobs that need to be automated, but it is ideal to get quick results.

### File View
Used to browser the HDFS file system, and also has the possiblity to both upload and view files. Pretty
self explanatory, as it only offers a file view GUI as an alternative to the shell.

# Weka
https://www.youtube.com/playlist?list=PLJbE6j2EG1pZnBhOg3_Rb63WLCprtyJag
https://weka.wikispaces.com/Use+WEKA+in+your+Java+code

# Installing

**Note that most of these instructions for installing IBM Open Platform are based on [this](http://www.ibm.com/support/knowledgecenter/en/SSPT3X_4.2.0/com.ibm.swg.im.infosphere.biginsights.install.doc/doc/installing_icnav.html), there are some modifications to simplify the steps.**

This guide is meant for clean installs or atleast enviroments which do not include previous installs of Ambari on it. There may be side effects of re-installing Ambari, in that case it may be easier to start with a clean install of RHEL. This has only for now been tested on a single host so it may not work on multiple nodes.

## Requirements
* Computer with atleast 40 GB disc space and 16 GB RAM
* Red Hat Enterprise Linux 7.2 (RHEL)
* IBM Open Platform 4.0.0.0
* USB Memory Stick

## Steps
### Preperation
1. Install Red Hat in your own preffered method until you can sign in. A guide can be found [here](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/).

2. By default the network card is not enabled on boot in RHEL, this can be changed by editing a file.
    ``` Shell
    vi /etc/sysconfig/network-scripts/devices/ifcfg-<network card>
    ```
    Change the following line and save the file.
    ``` Shell
    ONBOOT=YES
    ```
    Then reboot the machine and the network card should be working.

3. We need to register a subscription before we can use Yum. This is required as Yum is needed to install the different tools in later steps.
   ``` Shell
   subscription-manager register --username <username> --password <password> --auto-attach
   ```

4. Install nano because you have now realised that you are not hardcore enough to use vi.
    ``` Shell
    sudo yum install nano
    ```

5. Configure host file with FQDN

6. Generate SSH key

### Main
1. Log in to your Linux cluster as root, or as a user with root privileges.

2. Ensure that the nc package is installed on all nodes.
    ``` Shell
    yum install -y nc
    ``` 
If you installed the Basic Server option on your server, the nc package might not be installed, which might result in the failure on data nodes of the IBM Open Platform with Apache Hadoop.

3. Download the RPM file, which can be found [here](http://www-03.ibm.com/software/products/sv/ibm-open-platform-with-apache-hadoop). The filename will be in a similar format to "iop-4.1.0.0-1.el6.x86_64.rpm". Fastest way is to download the file on another computer and then moving it with a USB drive. Mounting the drive and moving the file can be done in the following way: 
    ``` Shell
    mkdir /media
    mount /device/<device name> /media
    mv iop-4.1.0.0-1.el6.x86_64.rpm /
    umount /device/<device name>
    ```
    Then run the following command to install the ambari.repo file into /etc/yum.repos.d. 
    ``` Shell
    yum install iop-4.1.0.0-1.el6.x86_64.rpm
    ```

4. Clean the yum cache on each node so that the right packages from the remote repository are seen by your local yum.
    ``` Shell
    yum clean all
    ```

5. Install the Ambari server on the intended management node, using the following command: 
    ``` Shell
    yum install ambari-server
    ``` 
    Accept the install defaults.

6. Set up the Ambari server run the following command: 
    ``` Shell 
    sudo ambari-server setup
    ``` 
   A Java JDK is installed as part of the Ambari server setup. **Tip: You might need to reboot your nodes if you see a message that SELinux is still enabled.**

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
**Note: You can use any available port other than 8080 that will allow you to connect to the Ambari server. In some networks, port 8080 is already in use. To use another port, do the following:**
    1. Edit the ambari.properties file.
    ``` Shell 
    nano /etc/ambari-server/conf/ambari.properties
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
The default username and password is required only for the first login. You SHOULD configure users and groups after the first login to the Ambari web interface. The port 8080 is the default. If you changed the default port in the previous step, use the modified port number.

11. On the Welcome page, click Launch Install Wizard.

12. On the Get Started page, enter a name for the cluster you want to create. The name cannot contain blank spaces or special characters. Click Next. 

13. On the Select Stack page, click the Stack version you want to install (IBM Open Platform with Apache Hadoop). Click Next **This needs to be checked**

14. On the Install Options page, complete the following two steps:
    1. In Target Hosts, add the list of hosts that the Ambari server will manage and the IBM Open Platform with Apache Hadoop software will deploy. Specify one node per line, as in the following example:
        ```
        host1.company.com
        host2.company.com
        host3.company.com
        host4.company.com
        ```
    The host name must be the fully qualified domain name (FQDN).
    
    2. Provide your SSH Private Key to automatically register hosts. Click SSH Private Key. The private key file is /root/.ssh/id_rsa, if the root user installed the Ambari server. If you installed as a non-root user, then the default private key is in the .ssh directory in the non-root user's home directory. Click Choose File to find the private key file you installed previously. You should have retained a copy of the SSH private key (.ssh/id_rsa) in your local directory when you set up password-less SSH (see Preparing your environment). Copy and paste the key into the text box manually. Click the Register and Confirm button. You have the option to either upload the private key file with the Ambari web interface or you can paste the content of the file to the web interface.

15. On the Confirm Hosts page, you check that the correct hosts for your cluster have been located. When you have confirmed the hosts, click Next.

16. On the Choose Services page, select the services you want to install. **Need to specify what to install**

17. On the Assign Masters page, assign the master nodes to hosts in your cluster for the services you selected. Refer to the right column for the default service assignments by host. You can accept the current default assignments. To assign a new host to run services, click the dropdown list next to the master node in the left column and select a new host. Click Next.

18. On the Assign Slaves and Clients page, assign the slave and client components to hosts in your cluster. You can accept the default assignments. Click all or none to decide the host assignments. Or, you can select one or more components next to a selected host (that is, DataNode, NodeManager, RegionServer, Flume, Client). Click Next. 
Tip: If you anticipate adding the Big SQL service at some later time, you must include all clients on all the anticipated Big SQL worker nodes. Big SQL specifically needs the HDFS, Hive, HBase, Sqoop, HCat, and Oozie clients. 

19. On the Customize Services page, select configuration settings for the services selected. Default values are filled in automatically when available and they are the recommended values. The installation wizard prompts you for required fields (such as password entries) by displaying a number in a circle next to an installed service. Click the number and enter the requested information in the field outlined in red. Make sure that the service port that is set is not already used by another component.  
Important: For example, the Knox gateway port is, by default, set as 8443. But, when the Ambari server is set up with HTTPs, and the SSL port is set up using 8443, then you must change the Knox gateway port to some other value.
Warning: Thoroughly review all of the directory settings for data and logs in the services configuration to make sure that the proper disks are used. This is especially important for Hadoop data directory settings such as namenode directories, and datanode direc.
Note: If you are working in an LDAP environment where users are set up centrally by the LDAP administrator and therefore, already exist, selecting the defaults can cause the installation to fail. Open the Misc tab, and check the box to ignore user modification errors.
For IBM BigInsights Enterprise Management moduleSpectrum ScaleIf you will be using Spectrum Scale, the settings for core-site, hdfs-site and hadoop-env are located on the Spectrum Scale tab.

20. When you have completed the configuration of the services, click Next.

21. On the Review page, verify that your settings are correct, click Deploy. 

22. The Install, Start, and Test page shows the progress of the installation. The progress bar at the top of the page gives the overall status while the main section of the page gives the status for each host. Logs for a specific task can be displayed by clicking on the task. Click the link in the Message column to find out what tasks have been completed for a specific host or to see the warnings that have been encountered. When the Ambari web interface displays messages about the install status and displays the Next button, click it to proceed to the next page.

23. On the Summary page, review the accomplished tasks. Click Complete to go to the IBM Open Platform with Apache Hadoop dashboard. 

### Views
1.
