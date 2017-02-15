# The Titanic dataset
## Basic Data

## Insights

## Visualising

### Gender
![Survival by gender](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/survival_by_gender.png)

What we first can see is there were a lot of men on the Titanic (Age is not considered here) and that rate of survival for men is very low. Women have a significantly higher chance of survival.

### Class&Gender
![Class and gender survival](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/class_and_gender_survival.png)


### Parch
![Survivors by parch](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/survivors_by_parch.png)
There seems to be a significantly lower chance of survival in the group where parch is 0. 

To judge wether this is likely to be due to the parch value itself, we will analyse if the different parch groups
have overrepresentation in any of the more obvious factors that give decreased survival chance.

![Parch by gender](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/parch_by_gender.png)
Notably the previously mentioned parch=0 group has a large overrepresentation of males. Males have a much lower
survival chance than females (See Gender section). It's therefore concluded that the parch value itself isn't markedly
affecting the survival chance.

### SibSp
![Survivors by sibsp](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/survivors_by_sibsp.png)
There seems to be a significantly lower chance of survival in the group where SibSp is 0.

To judge wether this is likely to be due to the parch value itself, we will analyse if the different parch groups
have overrepresentation in any of the more obvious factors that give decreased survival chance.

![SibSp by Gender](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/sibsp_by_gender.png)
Notably the previously mentioned SibSp=0 group has a large overrepresentation of males. Males have a much lower
survival chance than females (See Gender section). It's therefore concluded that the SibSp value itself isn't markedly
affecting the survival chance.


### Parch and SibSp to Family?

What if we instead combine the _Parch_ and _SibSp_ to a new field, _Family_. Does that give us anything?

![Family survival rate](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/fam_surv.png)

What we easily can see is that people with a family on the boat is more likely to survive. We know that a lot of the passengers is Males with no family. A male with a family on the boat is therefor more likely to survive when looking at this bar chart. So _Family_ have at least some impact.

### Embark
![Embarkment place vs survival](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/embarked.png)

It does right now seem like place of embarkment have no correlation with survival. However, it is needed to analyse this more e.g. see if people from a certain place have a higher chance of having a first class ticket. 

![Embarkment and class distribution](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/embarked_class_distribution.png)

Expanding on the previous bar char with class distribution:

The first thing I notice is that almost everyone from 'Q' is in third class but the rate of survival is still decent, I imagine it would be because the people in that group are mostly women or children, but that needs to be checked.

Half of the people that embarked in 'C' had first class tickets and about the other half had third class tickets. Very few had Second class tickets. People that embarked from 'C' has a pretty good chance of being "rich" and therefor a good chance of survival.

There is nothing in particular I can see from 'S'.

###Age
![Survivors by age](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/age_survival_rate.png)

The biggest age group was young adult to 38 year olds. However their seem to be none relation to who survived and who did not according to age. The few thing might be that the older generation has a lower survival rate then the rest of the age groups. Other than that it's not really any conclusion to be made from the data.


### Does the title in the name have any impact?
I noticed that every name had some kind of title. The name is in the form: __"Surname, Title. Firstname"__, this is not entirely true every time since some people have nicknames. But the name _ALWAYS_ starts with __"Surname, Title."__ From that we can easily parse out the title.

I printed out the count of every title that occurs and noticed that there are some in French _(Mlle, Mme)_, and some really rare ones, like _Jonkheer_, _Captain_, _the Countess_, _Major_, _Lady_ etc. I then parsed the french titles to their english correspondent and all the rare titles to _Rare_.

The results were:  

| Title | Mr | Mrs | Miss | Master | Rare | Dr |
| --- | --- | --- | --- | --- | --- | --- |
| **Total** | 517 | 127 | 184 | 40 | 16 | 7 |
| **Survived** | 81 | 101 | 129 | 23 | 5 | 3 |
| **Ratio** | 0.1567 | 0.795 | 0.7 | 0.575 | 0.3125 | 0.4286 |

The visualisation, which for some is easy to see is:

![Survivors by title](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Images/title_survival.png)

Master is male-only title so if a male is master, he has a higher chance of survival than if he would be a Mister. Married women have a higher survival rate than unmarried women. I am not entirely sure about rare titles, because some of the rare titles are military and some of them are really high class. I might need a separate title to group military titles. Also "Dr" might not have a high enough sample size to mean anything.

## SVM application
The SVM algorithm has been used to fascilitate machine learning on the dataset.   
An [initial attempt](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Code/SVM/titanic_data_prediction.py) used a majority of the fields to fit the SVM, without any further scrutiny in regards to excluding further data or including more refined datapoints.  
The [predicted survivors](https://github.com/cybercomgroup/Big_Data/blob/development/Cloudera/Code/SVM/predicted.csv) were scored on Kaggle, earning a 61% correctness. It should be possible to improve this by being selective with the data used as a training set.