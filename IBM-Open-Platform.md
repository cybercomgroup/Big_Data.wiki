# Navigation
* [Ambari](https://github.com/cybercomgroup/Big_Data/wiki/Ambari) - Web server for managing the cluster.
* [Java MapReduce](https://github.com/cybercomgroup/Big_Data/wiki/Java-MapReduce) - Main concept for parsing data.
* [Weka](https://github.com/cybercomgroup/Big_Data/wiki/Weka) - Machine learning tool for Java.
* [Hive](https://github.com/cybercomgroup/Big_Data/wiki/Hive) - Sql like syntax for writing MapReduce jobs.
* [HBase](https://github.com/cybercomgroup/Big_Data/wiki/HBase) - Database storage and querying in HDFS.
* [Oozie](https://github.com/cybercomgroup/Big_Data/wiki/Oozie) - Workflow management and scheduling tool.
* [Titanic Dataset](https://github.com/cybercomgroup/Big_Data/wiki/Titanic) - Open Source Dataset
* [Million Song Dataset](https://github.com/cybercomgroup/Big_Data/wiki/Million Song Dataset) - Open Source Dataset

# Setup
**Note that most of these instructions for installing IBM Open Platform are based on [this](http://www.ibm.com/support/knowledgecenter/en/SSPT3X_4.2.0/com.ibm.swg.im.infosphere.biginsights.install.doc/doc/installing_icnav.html) documentation, there are some modifications to simplify the steps.**

This guide is meant for clean installations or at least in environments which do not include previous installs of Ambari. There may be side effects of re-installing Ambari, in that case it may be easier to start with a clean install of **R**ed **H**at** E**nterprise **L**inux (**RHEL**). This has only for now been tested on a single host so it may not work in exactly the same way on multiple nodes.

### Requirements
* Computer with at least 40 GB disc space and 16 GB RAM
* Red Hat Enterprise Linux 7.3
* IBM Open Platform 4.2.0.0
* Roughly 2-3 hours, excluding download time.

# Steps
### Preparation
**1.** Install Red Hat in your own preferred method until you can sign in. A guide can be found [here](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/7/html/Installation_Guide/).

**2.** By default the network card is not enabled on boot in RHEL unless activated during the installation process, this can be changed by editing the configuration file for the interface you are going to use.

 1. Type `ls /etc/sysconfig/network-scripts/ -l | grep ifcfg` to get a list of installed network interfaces on your computer. Ours was named _enp0s25_.
 2. Open the configuration file by typing `vi /etc/sysconfig/network-scripts/ifcfg-enp0s25` if your interface-name is called _enp0s25_ as in our case.
 3. Change the following line `ONBOOT=NO` to `ONBOOT=YES` and save the file. Reboot the machine and the network card should be working again.

**3.** We need to register a subscription before we can use Yum. This is required as Yum is needed to install the different tools in later steps.  This can be done by running the following command: `subscription-manager register --username <username> --password <password> --auto-attach` where you replace <username> and <password> with the ones you used to register to be able to download RHEL.

**4.** If you are not familiar with using VI, you can install _Nano_ as texteditor instead by typing `sudo yum install nano`which is what we will be using for the rest of the guide.

#### Optional
If you are going to be using an DNS and similar to access your server/cluster via the internet, you have to configure the hosts file with a Fully Qualified Domain Name (FQDN). Simply open the `/etc/hosts` file in nano and add a line with the `Internet Protocol Adress (IP Adress)` of the machine you've installed RHEL on as well as a `DNS` on the same line. **TODO: Guide for using a DNS?**
 1. Open the hosts file with `nano /etc/hosts`
 2. Add your IP and FQDN, `192.168.0.3 www.someurl.com`

If you are using a laptop as work machine (as we are currently) but using another machine via SSH to work on it, you might want to disable so the computer does not enter sleep mode when you close the lid. This can be acomplished with the following steps:
 1. Open the following configuration file, `nano /etc/systemd/logind.conf`
 2. Uncomment and change the line `HandleLidSwitch=suspend` to `HandleLidSwitch=ignore` and save the file
 3. Restart the service, `systemctl restart systemd-logind.service`

### Installation
**1.** Log in to your Linux cluster as root, or as a user with root privileges.

**2.** Ensure that the `Netcat (nc)` and `Network Time Protocol (NTP)` packages are installed on all nodes, since it is used for reading and writing over network connections and having the time synchronized.
  1. Run `yum install -y nc` to install _NetCat_
  2. Run `yum install -y ntp`to install _NTP_
  3. Enable NTPDaemon with the `systemctl enable ntpd` command
  4. Start the NTPDaemon by typing, `systemctl start ntpd`

 The reason for this is if you installed the Minimal Server option on your server, these packages might not be installed, which might result in the failure on data nodes of the IBM Open Platform with Apache Hadoop.

**3.** Download the `RedHat Package Manager` (RPM) file, which can be found [here](http://www-03.ibm.com/software/products/sv/ibm-open-platform-with-apache-hadoop) so that when you run the installation command for `ambari-server` later the computer knows where to download and install it from. Make sure you select the `Native Installation Trial`, the filename will be in a similar format to `iop-4.1.0.0-1.el6.x86_64.rpm`. Fastest way is to download the file on another computer and then either moving it with a `USB Drive` or uploading it via `WinSCP`.

 Mounting the `USB Drive` and moving the file can be done in the following way:
 1. Find what _device name_ your USB drive has by typing `fdisk -l` in the terminal where you will see your hard drives and other storage devices connected to the computer. Your drive should be listed like `Disk /dev/sdb: 8076 MB, 8076132352 bytes, 15773696 sectors`, so the _device name_ is `dev/sdb` in this case.

 2. Type `mkdir /media` into the terminal to create a new folder to which you can mount the `USB Drive`

 3. Mount the `USB Drive` by typing `mount /dev/sdb /media` if your _device name_ was `dev/sdb`

 4. Move the RPM file to a suitable location, for example `/tmp` by typing `mv /media/iop-4.1.0.0-1.el6.x86_64.rpm /tmp`. You can use the _TAB-key_ to auto-complete the filename or you can browse the folder to find the file by typing `ls /media -l`.

 5. Unmount the `USB Drive` by typing `umount /dev/sdb`

 A guide for doing the same task via `WinSCP` can be found [here](https://winscp.net/eng/docs/guide_upload)

**4.** Finaly use `yum`to install the _IBM Open Platform_ RPM by typing `yum install /tmp/iop-4.1.0.0-1.el6.x86_64.rpm`

**5.** Clean the yum cache on each node so that the right packages from the remote repository are seen by your local yum by typing `yum clean all`

**6.** Install the Ambari server on the intended management node using the following command `yum install ambari-server`. Accept the install defaults.

**7.** To start the setup of the Ambari server, type `sudo ambari-server setup`

A Java JDK is installed as part of the Ambari server setup. **Tip: You might need to reboot your nodes if you see a message that SELinux is still enabled.**

**8.** Start the Ambari server, using the following command `sudo ambari-server start`

**9.** If the Ambari server had been installed on your node previously, the node may contain old cluster information. Reset the Ambari server to clean up its cluster information in the database, using the following commands.

    sudo ambari-server stop
    sudo ambari-server reset
    sudo ambari-server start


**10.** Now you should generate two SSH keys which will be used in a later step.
 1. Type `ssh-keygen` into the terminal, use the default filelocation to store the keys (`/root/.ssh/id_rsa` if you are logged in as root, else they will be located in `/home/usrname/.ssh/id_rsa` where _usrname_ is the username of the currently logged in account).
 2. Leave the _passphrase_ lines empty by pressing enter and then again.
 3. Enter `cat id_rsa.pub >> authorized_keys` to add the _public RSA SSH key_ to the list of authorized keys.
 4. Copy the _private RSA SSH key_ `/root/.ssh/id_rsa` to an _USB Drive_ or download it via _WinSCP_ in the same way that was mentioned above.

 **Note:** Make sure it is the _private_ (`id_rsa`) key you copy and not the _public_ one (`id_rsa.pub`)


**11.** Access the Ambari web user interface from a web browser by using the server name (the **F**ully **Q**ualified **D**omain **N**ame) on which you installed the software, and port 8080. For example, enter abc.com:8080.  
**Note:** You can use any available port other than 8080 that will allow you to connect to the Ambari server. In some networks, port 8080 is already in use. To use another port, do the following:
  1. Edit the _ambari.properties_ file, `nano /etc/ambari-server/conf/ambari.properties`
  2. Add a line in the file to select another port, `client.api.port=8081`
  3. Save the file and restart the _Ambari server_, `sudo ambari-server restart`

**12.** Log in to the Ambari server (http://www.abc.com:8080) with the default username and password: **admin/admin**.
The default username and password is required only for the first login. You **should** configure users and groups after the first login to the Ambari web interface. The port 8080 is the default. If you changed the default port in the previous step, use the modified port number.

  **Note:** If you are unable to connect (For example you get _connection refused_ as an error in your web browser) this is likely due to the firewall in **RHEL** is blocking the connection. If so, do the following:
  1. Open the port you have decided to use (8080 as default) by typing `sudo firewall-cmd --zone=public --add-port=8081/tcp --permanent`
  2. Reload the firewall settings with the `sudo firewall-cmd –reload` command
  3. You can verify that the port got opened by running `iptables-save | grep 8080` which should return something similar to `-A IN_public_allow -p tcp -m tcp --dport 8080 -m conntrack --ctstate NEW -j ACCEPT`

  **Note:** It can take a minute or two before the changes are active, you can force the firewall to restart to speed things up with `service firewalld restart` and verify that it is up and running again by typing `systemctl status firewalld`


**13.** On the Welcome page, click `Launch Install Wizard`.

**14.** On the Get Started page, enter a name for the cluster you want to create. The name cannot contain blank spaces or special characters. Click Next.

**15.** On the _Select Stack page_, click the Stack version you want to install (Called `BigInsights4.2` in the 4.2 release of _IBM Open Platform with Apache Hadoop_, you can verify that you have selected the correct one by clicking on _advanced repository options_ and see that **RHEL 7.0** is selected alongside **IOP-4.2**). Click Next

**16.** On the Install Options page, complete the following two steps:

 1. In Target Hosts, add the list of hosts that the Ambari server will manage and the IBM Open Platform with Apache Hadoop software will deploy. Specify one node per line, as in the following example:

        host1.company.com
        host2.company.com
        host3.company.com
        host4.company.com

 The host name must be the fully qualified domain name (FQDN).

 2. Provide your SSH Private Key to automatically register hosts. Click SSH Private Key. The private key file is the `/root/.ssh/id_rsa` file you copied earlier in step **10**

**17.** On the Confirm Hosts page, you check that the correct hosts for your cluster have been located. When you have confirmed the hosts, click Next.

**18.** On the Choose Services page, select the services you want to install. **TODO: Need to specify what to install**

**19.** On the Assign Masters page, assign the master nodes to hosts in your cluster for the services you selected. Refer to the right column for the default service assignments by host. You can accept the current default assignments. To assign a new host to run services, click the dropdown list next to the master node in the left column and select a new host. Click Next.

**20.** On the Assign Slaves and Clients page, assign the slave and client components to hosts in your cluster. You can accept the default assignments. Click all or none to decide the host assignments. Or, you can select one or more components next to a selected host (that is, DataNode, NodeManager, RegionServer, Flume, Client). Click Next.
**Tip: If you anticipate adding the Big SQL service at some later time, you must include all clients on all the anticipated Big SQL worker nodes. Big SQL specifically needs the HDFS, Hive, HBase, Sqoop, HCat, and Oozie clients.**

**21.** On the Customize Services page, select configuration settings for the services selected. Default values are filled in automatically when available and they are the recommended values. The installation wizard prompts you for required fields (such as password entries) by displaying a number in a circle next to an installed service. Click the number and enter the requested information in the field outlined in red. Make sure that the service port that is set is not already used by another component.

**22.** When you have completed the configuration of the services, click Next.

**23.** On the Review page, verify that your settings are correct, click Deploy.

**24.** The Install, Start, and Test page shows the progress of the installation. The progress bar at the top of the page gives the overall status while the main section of the page gives the status for each host. Logs for a specific task can be displayed by clicking on the task. Click the link in the Message column to find out what tasks have been completed for a specific host or to see the warnings that have been encountered. When the Ambari web interface displays messages about the install status and displays the Next button, click it to proceed to the next page.

**25.** On the Summary page, review the accomplished tasks. Click Complete to go to the IBM Open Platform with Apache Hadoop dashboard.
