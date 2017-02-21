# Introduction
Weka is a powerful tool for machine learning, it includes loads of different techniques and algorithms. It is possible to access these tools in different ways, either by using their GUI based program or embed the libraries in your code.

###Useful links:
* [Weka wiki page](http://weka.wikispaces.com/) 
* [Weka tutorial on Youtube](https://www.youtube.com/playlist?list=PLJbE6j2EG1pZnBhOg3_Rb63WLCprtyJag)
* [How to use Weka in your java code](https://weka.wikispaces.com/Use+WEKA+in+your+Java+code)
* [Download](http://www.cs.waikato.ac.nz/ml/weka/downloading.html)
 
###Input
The input we used with Weka is primarely .arff and .xrff formats, the .arff is similar to the CSV files and the .xrff and XML is alike. Weka requires you to define what values the different attributes can obtain and it has its own converter tool for CSV files which was not sufficient for us. We have a good example of its weakness in the Titanic dataset where survived is either 1 or 0 (Alive/Dead) but the converter recognizes this as a numeric value, although depending on method it might be desirable.

####.arff
Our Example:
```XML 
@relation train02-15_17-16-32

@attribute PassengerId numeric
@attribute Survived {0,1}
@attribute Pclass numeric
@attribute Name {Mr,Mrs,Miss,Master,Don,Rev,Dr,Mme,Ms,Major,Lady,Sir,Mlle,Col,Capt,'the Countess',Jonkheer}
@attribute Sex {male,female}
@attribute Age {-1,0,1}
@attribute SibSp numeric
@attribute Parch numeric
@attribute Ticket string
@attribute Fare numeric
@attribute Cabin numeric
@attribute Embarked {S,C,Q}

@data
1,0,3,Mr,male,1,1,0,A/5,7.25,0,S
2,1,1,Mrs,female,1,1,0,PC,71.2833,1,C
3,1,3,Miss,female,1,0,0,STON/O2.,7.925,0,S
```

Here you can see that each attribute has a name and a datatype: [(Source)](http://weka.sourceforge.net/doc.dev/weka/core/Attribute.html)
* **numeric**: 
This type of attribute represents a floating-point number.
* **nominal**: 
This type of attribute represents a fixed set of nominal values.
* **string**: 
This type of attribute represents a dynamically expanding set of nominal values. Usually used in text classification.
* **date**: 
This type of attribute represents a date, internally represented as floating-point number storing the milliseconds since January 1, 1970, 00:00:00 GMT. The string representation of the date must be ISO-8601 compliant, the default is yyyy-MM-dd'T'HH:mm:ss.
* **relational**: 
This type of attribute can contain other attributes and is, e.g., used for representing Multi-Instance data. (Multi-Instance data consists of a nominal attribute containing the bag-id, then a relational attribute with all the attributes of the bag, and finally the class attribute.)

###GUI
We found that the GUI is a good tool to try things and get in touch with what is possible in the library, exploring the input and output formats. The weakness would be that it is as far as we know impossible to combine some tasks automaticly, for example you can not select the 4 best attributes automaticly and use them but it is easy to do with a few clicks.

#Code
[Examples from SVN](https://svn.cms.waikato.ac.nz/svn/weka/)
##TODO
[How to use Weka in your java code](https://weka.wikispaces.com/Use+WEKA+in+your+Java+code)