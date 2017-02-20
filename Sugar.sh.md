# Introduction
Simple shell script to simplify the process of running MapReduce jobs. It was initially meant only for specifying a MapReduce Jar file and an input and output directory, but the ability to speicify a second Jar for Weka processing has been added. This is just used to simplify the process and chain the two jobs together.

# How To
Important to note that the input and output directories refer to HDFS and not the loacal file system. The Weka jar is optional but the first three parameters are required for the script to run.

``` Shell
sh sugar.sh <input> <output> <MapReduce> <Weka>
```

The script will check so that the input directory and the MapRedeuce file exists. It will then attempt to start a MapReduce job, one thing to note is that the output directory will be modified to a subdirectory named after the current date. This will be done in the format of 'd-m-y_M:H', this is done as an output directory with the same name may not exist.

# Issues
Right now the Jar files are expected to exist in the local directory but it may be better if they are also stored in HDFS. More research is needed to determine if there are any drawbacks with this solution.
