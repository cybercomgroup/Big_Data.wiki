# The Cloudera platform

## Installation
There are several ways of installing Cloudera. Using the Cloudera Manager, manually and using a QuickStart VM from Cloudera.

### QuickStart VM
Using one of clouderas quickstart vm images is probably the easiest way of installing and testing cloudera. Install VMware Player or VirtualBox on your machine, then download the corresponding image from
[cloudera's quickstart vm webpage](https://www.cloudera.com/downloads/quickstart_vms/5-8.html). 

Create a new Virtual Machine using _Other Linux x64_ as your OS. Cloudera recommends 4GB RAM but we suggest 8GB+ of RAM in order for it work properly. For hard drive, use existing hard drive. Choose the unpacked file of VMware/VirtualBox image you downloaded. _(Virtual Box images has a .vmdk file extension)_

Cloudera should now be installed on a CentOS in your VM.
It is recommended to read through [cloudera's documentation](https://www.cloudera.com/documentation/enterprise/5-7-x/topics/cloudera_quickstart_vm.html) on the quickstart VM.

You should consider [installing Anaconda](https://github.com/cybercomgroup/Big_Data/wiki/Python) if you plan on using python for analysing your data on hdfs. Anaconda is basically all data science and machine learning python libs bundled.

#### Docker.
Cloudera also supports using docker. Please read [this docker guide](https://github.com/cybercomgroup/Big_Data/wiki/Docker) to install and use docker. __We recommend that you do not use docker. It might be easy to install, but there are no real good way of saving your progress.__

### Cloudera Manager


### Pseudo-distributed mode



## Cloudera Tools
### [Hive](https://github.com/cybercomgroup/Big_Data/wiki/Hive)
### [Python](https://github.com/cybercomgroup/Big_Data/wiki/Python)  
### [pySpark](https://github.com/cybercomgroup/Big_Data/wiki/pySpark)

## Datasets
### [Titanic](https://github.com/cybercomgroup/Big_Data/wiki/Titanic)
### [Million Song Dataset](https://github.com/cybercomgroup/Big_Data/wiki/Million Song Dataset)

## Machine learning
### [Support Vector Machine(SVM)](https://github.com/cybercomgroup/Big_Data/wiki/SVM)
### [K-Nearest Neighbor](https://github.com/cybercomgroup/Big_Data/wiki/K-Nearest Neighbor)