# Titanic EDA Project (Pandas)

Exploratory Data Analysis on the Titanic dataset using Python and Pandas.

## Dataset
- Source: Kaggle - Titanic: Machine Learning from Disaster
- 891 rows, 12 columns
- Features: PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked

## Analysis Performed
- Data loading and exploration (head, info, describe)
- Missing values check (Age: 177, Cabin: 687, Embarked: 2)
- Survival rate by passenger class (groupby)
- Survival count visualization (bar chart)

## Concepts Used
- Pandas DataFrame operations
- Data filtering with masks
- GroupBy and aggregation
- Missing value handling (isnull, dropna, fillna)
- Matplotlib visualization

## Libraries Used
- Pandas
- Matplotlib

## How to Run
```bash
jupyter notebook Titanic.ipynb
```
