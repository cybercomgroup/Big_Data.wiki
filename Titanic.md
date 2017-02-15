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