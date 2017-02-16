# K-Nearest neightbor algorithm(KNN)
## What is it
Using nearest neighbor for machine learning doesn't require any learning process(in difference to say SVM). The whole training set(supervised learning) is stored and used as a model directly. 
The algoritm works by searching for the value in the training set most alike to the one a prediction is asked for on.

## In python
A simple test [kNN_simple_test.py](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Code/kNN/kNN_simple_test.py)  

## When to use KNN
KNN is a non-parametric algorithm. This means that it makes no assumptions and doesn't try to make generalisations in regards to the training data. Real life data often isn't structured in ways that will lend itself to the assumptions made on the data by a parametric algorithm, making KNN highly usefull in many cases.  
Succintly it doesn't try to be 'smart' about it's predictions, which can be a positive or a negative.

## Datasets KNN has been applied on by the group
[Titanic Dataset](https://github.com/cybercomgroup/Big_Data/wiki/Titanic)