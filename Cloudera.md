# The Cloudera platform

## Navigation
## Cloudera Tools
### [Hive](https://github.com/cybercomgroup/Big_Data/wiki/Hive)
### [Python](https://github.com/cybercomgroup/Big_Data/wiki/Python)  
### [pySpark](https://github.com/cybercomgroup/Big_Data/wiki/pySpark)

## Datasets

We have looked into and analyzed two datasets. Information about them and our results can be find under its corresponding link.
* [Titanic](https://github.com/cybercomgroup/Big_Data/wiki/Titanic)
* [Million Song Dataset](https://github.com/cybercomgroup/Big_Data/wiki/Million Song Dataset)

## Machine learning
### [Support Vector Machine(SVM)](https://github.com/cybercomgroup/Big_Data/wiki/SVM)
### [K-Nearest Neighbor](https://github.com/cybercomgroup/Big_Data/wiki/K-Nearest Neighbor)

## Installation
There are several ways of installing Cloudera. Using the Cloudera Manager, manually and using a QuickStart VM from Cloudera.

### QuickStart VM
Using one of clouderas quickstart vm images is probably the easiest way of installing and testing cloudera. It is also the what we recommend when trying out or testing cloudera. Install VMware Player or VirtualBox on your machine, then download the corresponding image from
[cloudera's quickstart vm webpage](https://www.cloudera.com/downloads/quickstart_vms/5-8.html). 

Create a new Virtual Machine using _Other Linux x64_ as your OS. Cloudera recommends 4GB RAM but we suggest 8GB+ of RAM in order for it work properly. For hard drive, use existing hard drive. Choose the unpacked file of VMware/VirtualBox image you downloaded. _(Virtual Box images has a .vmdk file extension)_

Cloudera should now be installed on a CentOS in your VM.
It is recommended to read through [cloudera's documentation](https://www.cloudera.com/documentation/enterprise/5-7-x/topics/cloudera_quickstart_vm.html) on the quickstart VM.

You should consider [installing Anaconda](https://github.com/cybercomgroup/Big_Data/wiki/Python) if you plan on using python for analysing your data on hdfs. Anaconda is basically all data science and machine learning python libs bundled.

#### Cloudera using Docker
Cloudera also supports using docker. Please read [this docker guide](https://github.com/cybercomgroup/Big_Data/wiki/Docker) to install and use docker. __We recommend that you do not use docker. It might be easy to install, but there are no real good way of saving your progress.__

### Cloudera Manager
_TO DO_

### Pseudo-distributed mode
It is possible to install CDH, without the cloudera manager in pseudo-distributed mode. This basically means that JVM:s are created to act as nodes in a cluster. The process of installing in pseudo distributed mode is not recommended. It takes a very long time with many files to manually configure and it's also not guaranteed it will work. Another disadvantage is that you will not get the Cloudera Manager, which is a great tool for managing your cluster.

If you are however interested, even against our recommendation, the [cloudera documentation for installing CDH in pseudo distributed mode](https://www.cloudera.com/documentation/enterprise/5-9-x/topics/cdh_qs_cdh5_pseudo.html) is a good place to start. You will however need to look for solutions to issues etc in other parts of the internet. The cloudera community forum should suffice. 