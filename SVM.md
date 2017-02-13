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