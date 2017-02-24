# Python for Cloudera

## Installing Anaconda
Anaconda is a collection of python modules to easily analyse data.

Installing Anaconda is very simple, just follow [this](https://docs.continuum.io/anaconda/install#linux-install) link for installing on Ubuntu and it should work just fine.

Just beware that the `$ python` command starts a python 3.x shell and not a python 2.7.x shell.

## Installing Pydoop
Pydoop is a module in python to easily access the Hadoop Distributed File System and create Map Reduce-jobs.

Pydoop is most easily installed using Anaconda. But first we need to downgrade Anaconda's python since pydoop doesn't seem to have a stable release for python 3.6. We do this by running: `$ conda install xz=5.0.5`. I am not entirely sure what this does, but it downgrades the anaconda modules so pydoop can run. Now install pydoop using conda: `$ conda install -c ijstokes pydoop=1.2.0`.

Write a short python script, I used:
```python 
import pydoop.hdfs as hdfs

hdfs.mkdir("test")
hdfs.dump("hello hadoop", "test/hello.txt")

text = hdfs.load("test/hello.txt")
print(text)
```
You can certainly decrypt what the code is doing. Run the script using `python2 <name>.py`, note __python2__, there is some issue when python3 renamed _unicode_ to _str_ or something like that. Make sure that the script runs.

If you want to you can now update anaconda again: `$ conda update --all`

Read [this](https://crs4.github.io/pydoop/tutorial/index.html) basic tutorial to get familiarized with pydoop and its tools.

## MapReduce with python
_TO DO_

```
$ hadoop jar /usr/lib/hadoop-mapreduce/hadoop-streaming-2.6.0-cdh5.10.0.jar -file /home/bigdata/Big_Data/Cloudera/Code/mapreduce/mapper.py -mapper mapper.py -file /home/bigdata/Big_Data/Cloudera/Code/mapreduce/reducer.py -reducer reducer.py -input testing/test.csv -output output
```
_This Wiki entry is WIP_

## h5 file format
Python is **NOT** recommended for use in map/reduce jobs for hadoop on .h5 files.  
In Hadoop, Python and other non-java languages perform map and reduce functions by feeding the desired input into the function from stdin. .h5 files are hierarchical in structure, and therefore their contents are accessed in much the same way as files in a file system.  
This means that they need to be read in their entirety in order to extract their contents, which cannot be done through stdin input.