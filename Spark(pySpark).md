# Spark(pySpark)
## What is it
<Basic info here>
Spark has two different types of functions:  
**Transformations**  
Transformations always return a RDD object, and use lazy evaluation. This means that the function is not actually performed until an Action-function tries to utilise the RDD object. RDD objects can have a stack of transformation functions waiting to be executed. The point of this is to enable better performance through piping transformation- and action functions together.   
One implication of this however is that it's not possible to code a lone transformation function and then attempt to use the assumably resulting RDD object with a non-Spark method. If there is no need for an action function, then a dummy action function must still be invoked in order to trigger the lazy evaluation.  
Transformation functions are: _map(), reduceByKey() _   
  
**Actions**  
  
Action functions are: _take(), reduce(), saveAsTextFile(), collect() _ 
  
## Map/Reduce
 