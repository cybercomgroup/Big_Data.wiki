# Install and Setup

**Note that most of these instructions come from [here](http://www.ibm.com/support/knowledgecenter/en/SSPT3X_4.2.0/com.ibm.swg.im.infosphere.biginsights.install.doc/doc/installing_icnav.html), there are some modifications to simplify the steps.**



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


