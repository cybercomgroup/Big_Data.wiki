# Layers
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

### Ganglia
An Open Source tool for monitoring high-performance computing systems.

### Nagios
An Open Source tool for monitoring systems, services, and networks.

### Apache Sqoop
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

# Views
Here you can create views for the different applications installed on the ambari server, for example you can create a view for browsing the HDFS or a simple query manager for HQL

### Hive View
The easiest way to run Hive queries without having to SSH into the master server. One thing to note is
that the signed in user in Ambari needs to have the proper permissions for the HDFS file beign accessed.
This is a very useful tool together with the File View for testing purposes. It may not be ideal when
running larger more complex jobs that need to be automated, but it is ideal to get quick results.

### File View
Used to browser the HDFS file system, and also has the possiblity to both upload and view files. Pretty
self explanatory, as it only offers a file view GUI as an alternative to the shell.

# Hadoop User Experience (HUE)
Offers for the most part the same functionality as Ambari Views does, but is problematic to use. There it includes certain dependancies which are not supported on RedHat making it a difficult procedure to install. It is not worth the
effort as Ambari Views offer the same features and RedHat support doesnt seem like a priority. Additionally certain versions seems to have feature breaking bugs on RedHat making it totally unusable.
