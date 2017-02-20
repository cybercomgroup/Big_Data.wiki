# Introduction
Simple shell script to simplify the process of running MapReduce jobs. It was initially meant only for specifying a MapReduce Jar file and an input and output directory, but the ability to speicify a second Jar for Weka processing has been added. This is just used to simplify the process and chain the two jobs together.

# How To
Important to note that the input and output directories refer to HDFS and not the loacal file system. The Weka jar is optional but the first three parameters are required for the script to run.

``` Shell
 sh sugar.sh <input> <output> <MapReduce> <Weka>
```
