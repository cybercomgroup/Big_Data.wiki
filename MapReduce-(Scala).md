# Order of operations
## Retrieve the data of interest(in this case just created)
val lines = sc.parallelize(List("This is","an example"))

## Map operation
val length = test.map(line => line.length)
length.collect()
//Remap so the list is: {7, 10}, the length of each subarray. These values are returned to the val lines(!)

## Reduce operation
length.map(line => (line.length)).reduce((a,b) => a+b)
//Sum the contents of val lines = 17