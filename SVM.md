# Support Vector Machine

## What is it
The idea behind SVM is to define a hyperplane that lies inbetween all the different classes relevant for your application. The hyperplane's function is designed in such a way that different input will be placed into one of the available classes. 
![SVM](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/SVM.png)  
The classes themselves can for example be different objects with distinct visual features, where the hyperplane function is designed to see the difference between them and point out what is what in a picture.

## SVM in Python
An easy way to use SVM is to import and bind the machine to a variable for use: 
_from sklearn import svm_
_variable = svm.SVC()_

### Supervised Learning
The machine should be fitted against the training data available to produce a suitable hyperplane. This is done with the 'fit' method.
_svm.fit(X, y)_
X is the data points available
y is the correct, known classification

With the machine fitted against the data, predictions on unknown data can be made. This is done with the 'predict' method.
_svm.predict(data_on_same_form_as_in_X)_

A simple example can be found at [simple_test.py](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Code/SVM/simple_test.py)  
This code fits the machine with a training set meant to teach it to assign coordinates <=[2,2] to value 0, and coordinates >[2,2] to value 1.
What's printed on running is:   
_....  
[-1,-1] classified as: 0  
[1,2] classified as: 0  
[2.4,2.4] classified as: 0  
[2.5,2.5] classified as: 0  
[2.6,2.6] classified as: 1  
[6,6] classified as: 1  
...._  
**What we learn from this is that the SVM machine will assign a value to classes by rounding down when insufficient data is present to determine which class it should classify a value-set as.**

## Kernels
Two kernels have been utilized so far, the linear one and radial basis function(rbf).  
If given complete, proper training data, a gaussian kernel(rbf is one!) should outperform or break even with
a linear one.  
A supposed advantage of the linear kernel is it's speed of predicting, although notably the group has experienced the opposite during useage.  
One useful feature of the linear kernel however is the possibility to view how the algorithm chose to weight the different
parameters of the training set. This allows some insight into which parameters that are important for decision making, which should be refined to be usefull or even which ones are possibly diluting the function.

## When to use SVM
SVM is typically applicable in classification problems
### Advantages
SVM gives access to non-linear algorithms, typically allowing for greater prediction power than linear algorithms.
### Disadvantages
Transforms data to new dimensions -> Gives no insight into the different paramters weight, their importance or lack thereof in the decision process.

## Datasets SVM has been applied on by the group
[Titanic Dataset](https://github.com/cybercomgroup/Big_Data/wiki/Titanic)