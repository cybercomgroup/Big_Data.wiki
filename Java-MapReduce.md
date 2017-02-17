# Introduction

MapReduce jobs are split into two process. The Map function with filters the input data and splits it into key/value pairs and the reduce function which summarizes the mapped data, such as counting an occurence.

# How To

[This](https://www.tutorialspoint.com/map_reduce/map_reduce_combiners.htm) is a great recourse for learning the basics of how MapReduce in java works. It is the basic example of doing a word count of a text file, with an explanation of each step in the process. The easiest way to build the code is to use Maven to download the required libraries, use the following dependancy.
``` XML
<!-- https://mvnrepository.com/artifact/org.apache.hadoop/hadoop-client -->
<dependency>
    <groupId>org.apache.hadoop</groupId>
    <artifactId>hadoop-client</artifactId>
    <version>2.7.3</version>
</dependency>
```´

After building move it to a directory the user has access to, and run the following command.

``` Shell
hadoop fs -mkdir /user/root/input
haddop fs -copyFromLocal words.txt /user/root/input
hadoop jar WordCount.jar /user/root/input /user/root/output
```

Note that the input and output files are located in HDFS and not in the local file system. That is why you either have to run the first two commands, or do the same thing from the Ambari File View. The first command create the directory input and the second command moves the "words.txt" file into that new directory. All folders in the input directory will be used, so make a note of what is present in it as unexpected results may occur otherwise. The result will be put in a file called Part-00000 present in the output directory.

## Debug Enviroment

We need a solution of effectivly run java code, without manually moving the jar file each time.

# Common Problems

* File permissions are pretty important when running the jar file, as it will fail if it does not have read/write access to both the input and output folder. It does not seem to be enough to just have permissions for the separate files in the specified folder.

* For some reason there is an error if the speicified output folder already exists. Either it is a permission issue or it could be solved with a shell script which removes the directory each time its run. **PLEASE INSERT SOLUTION**
