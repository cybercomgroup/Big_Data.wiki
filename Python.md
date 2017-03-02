# Python for Cloudera

## Installing Anaconda

### Installing Anaconda on a local system.
Anaconda is a collection of python modules to easily analyse data.

Installing Anaconda is very simple, just follow [this](https://docs.continuum.io/anaconda/install#linux-install) link for installing on Ubuntu and it should work just fine.

Just beware that the `$ python` command starts a python 3.x shell and not a python 2.7.x shell.

### Installing Anaconda on a cluster.
To be able to use anaconda libraries in e.g. mapreduce jobs, anaconda needs to be installed on every node, in the same place. Fortunately this is easy in Cloudera.

Before installing Anaconda on a cluster, it requires that the cluster use parcels, not packages.
If you used one of the QuickStart VM images from cloudera, there should be a desktop icon saying _Migrate to Parcels_, pressing that will start migrating the cluster.

If you did not use the QuickStart VM and have your cluster set up as depending on packages. Please read the cloudera [documentation](https://www.cloudera.com/documentation/enterprise/5-9-x/topics/cm_ig_migrating_packages_to_parcels.html) on migrating a cluster.

[This blogpost](http://blog.cloudera.com/blog/2016/02/making-python-on-apache-hadoop-easier-with-anaconda-and-cdh/) on cloudera is a very easy tutorial on how to install the Anaconda parcel.


## ~~Installing Pydoop~~
~~Pydoop is a module in python to easily access the Hadoop Distributed File System and create Map Reduce-jobs.~~

~~Pydoop is most easily installed using Anaconda. But first we need to downgrade Anaconda's python since pydoop doesn't seem to have a stable release for python 3.6. We do this by running: `$ conda install xz=5.0.5`. I am not entirely sure what this does, but it downgrades the anaconda modules so pydoop can run. Now install pydoop using conda: `$ conda install -c ijstokes pydoop=1.2.0`.~~

~~Write a short python script, I used:~~
```python 
import pydoop.hdfs as hdfs

hdfs.mkdir("test")
hdfs.dump("hello hadoop", "test/hello.txt")

text = hdfs.load("test/hello.txt")
print(text)
```
~~You can certainly decrypt what the code is doing. Run the script using `python2 <name>.py`, note __python2__, there is some issue when python3 renamed _unicode_ to _str_ or something like that. Make sure that the script runs.~~

~~If you want to you can now update anaconda again: `$ conda update --all`~~

~~Read [this](https://crs4.github.io/pydoop/tutorial/index.html) basic tutorial to get familiarized with pydoop and its tools.~~

**We ended up not using pydoop while it might be easy to read files, it is unintuitive and limited when creating mapreduce jobs.**

## MapReduce with python
MapReduce in python takes use of hadoop streaming. Which basically means that the mapper and reducer communicates via stdin/stdout.

It is very important that the _shebang_ `!#/usr/bin/env python` is at the top of the mapper.py and reducer.py, otherwise it won't work. Just to be sure, also set the mapper.py and reducer.py to executable. `$ chmod +x mapper.py`, `$ chmod +x reducer.py`

A simple mapper might look something like:
```python
#!/usr/bin/env python
import sys

for line in sys.stdin:
    line = line.split(',')
    print(line[0], 1)
```

I won't discuss the principles of MapReduce and how to create them, it is assumed you know that.
It is possible to use libs such as numpy etc, but in order to that, numpy needs to be installed on every node on the cluster. It is also possible to send in the command. But that will not be discussed here.

When you have your mapper and reducer, you can run MapReduce job using:
```
$ hadoop jar /usr/lib/hadoop-mapreduce/hadoop-streaming-2.6.0-cdh5.10.0.jar -file /home/bigdata/Big_Data/Cloudera/Code/mapreduce/mapper.py -mapper mapper.py -file /home/bigdata/Big_Data/Cloudera/Code/mapreduce/reducer.py -reducer reducer.py -input testing/test.csv -output output
```

Or in QuickStart VM:
`$ hadoop jar /opt/cloudera/parcels/CDH/lib/hadoop-mapreduce/hadoop-streaming.jar -file ... -mapper ... -file ... - reducer .... -input ... -output ....
`

In some cases you might not need a reducer, and can the use `reducer NONE`. When the job is done, the output will be in output/part-00000 _(Most likely)_, in your hdfs.

This particular method takes use of the _hadoop streaming jar_, which basically is a wrapper that let's you program in many different languages where the mapper and reducer communicate via _stdin_ and _stdout_.

The `$ hadoop jar ... -file ... -mapper ... -file ... -reducer ... -input ... -output ... ` is basically the unix command `$ mapper.py < inputfile | reducer.py > output.py`, which you should use to test your mapper and reducer.

## h5 file format
Python is **NOT** recommended for use in map/reduce jobs for hadoop on .h5 files.  
In Hadoop, Python and other non-java languages perform map and reduce functions by feeding the desired input into the function from stdin. .h5 files are hierarchical in structure, and therefore their contents are accessed in much the same way as files in a file system.  
This means that they need to be read in their entirety in order to extract their contents, which cannot be done through stdin input.