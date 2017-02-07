# Order of operations
## Simple example
### Retrieve the data of interest
val lines = sc.parallelize(List("This is","an example"))  
/// Figure out how to pull the data from HDFS stat!!

### Map operation
val length = test.map(line => line.length)
length.collect()
//Remap so the list is: {7, 10}, the length of each subarray. These values are returned to the val lines(!)

### Reduce operation
length.map(line => (line.length)).reduce((a,b) => a+b)
//Sum the contents of val lines = 17