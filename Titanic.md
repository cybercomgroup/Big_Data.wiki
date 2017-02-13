# The Titanic dataset
## Basic Data

## Insights

## Visualising

### Gender
![Survival by gender](https://github.com/cybercomgroup/Big_Data/blob/development/Images/survival_by_gender.png)

What we first can see is there were a lot of men on the Titanic (Age is not considered here) and that rate of survival for men is very low. Women have a significantly higher chance of survival.

### Class&Gender
![Class and gender survival](https://github.com/cybercomgroup/Big_Data/blob/development/Images/class_and_gender_survival.png)


### Parch
![Survivors by parch](https://github.com/cybercomgroup/Big_Data/blob/development/Images/survivors_by_parch.png)
There seems to be a significantly lower chance of survival in the group where parch is 0. 

To judge wether this is likely to be due to the parch value itself, we will analyse if the different parch groups
have overrepresentation in any of the more obvious factors that give decreased survival chance.

![Parch by gender](https://github.com/cybercomgroup/Big_Data/blob/development/Images/parch_by_gender.png)
Notably the previously mentioned parch=0 group has a large overrepresentation of males. Males have a much lower
survival chance than females (See Gender section). It's therefore concluded that the parch value itself isn't markedly
affecting the survival chance.

### SibSp
![Survivors by sibsp](https://github.com/cybercomgroup/Big_Data/blob/development/Images/survivors_by_sibsp.png)
SibSp is judged to not have a consistent effect on an individual's chance of survival.
