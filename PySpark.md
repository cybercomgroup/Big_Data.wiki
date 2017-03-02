# Spark(pySpark)
## What is it
<Basic info here>
Spark has two different types of functions:  
* **Transformations**  
Transformations always return a RDD object, and use lazy evaluation. This means that the function is not actually performed until an Action-function tries to utilise the RDD object. RDD objects can have a stack of transformation functions waiting to be executed. The point of this is to enable better performance through piping transformation- and action functions together.   
One implication of this however is that it's not possible to code a lone transformation function and then attempt to use the assumably resulting RDD object with a non-Spark method. If there is no need for an action function, then a dummy action function must still be invoked in order to trigger the lazy evaluation.  
Transformation functions are: map(), reduceByKey()  
  
* **Actions**  
In difference to transformations, action functions are executed immediately upon method call. 
Action functions are: take(), reduce(), saveAsTextFile(), collect()  
  
  
**Any code ran as part of a PySpark job will be distributed on the hadoop cluster**. For this reason the map, filter and reduce functions are not the actual windows toward distributing the workload, but simply methods for applying a function to all items in a file or object.
  
## Map/Filter/Reduce
  
All of these functions can be applied to the standard Spark rdd files, and as any other code that's part of a Spark job their workload will be distributed on the hadoop cluster. The functions that are applied by either of the functions can be written either as lambda or explicit, named functions:  
(1)`rdd.map(lambda line: line.split(','))`   
  
(2)`def splitter(line):`   
`return line.split(',')`   
`rdd.map(lambda line: splitter(line))`  
1 and 2 are equivalent.

## How to use it

PySpark is very easy to use and what we recommend when accessing data on _HDFS_, writings to HDFS, and MapReduce jobs.

```python
from pyspark import SparkConf
from pyspark import SparkContext

conf = SparkConf()
conf.setMaster('yarn-client')
conf.setAppName('JobName')
sc = SparkContext(conf=conf)

rdd = sc.textFile("hdfs:///hadoop_user/file.txt")
.
.
.
.
.
.
```
This a code sample of how to set up a simple PySpark job and loading a file from HDFS. The file is in the RDD format when you read it using the spark context, and you need to handle it accordingly.

You can then run your script as a spark job using:  
```$ PYSPARK_PYTHON=/opt/cloudera/parcels/Anaconda/bin/python spark-submit <file>.py```. 
