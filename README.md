# Titanic Dataset - Exploratory Data Analysis (EDA)

## Project Overview

This project performs **Exploratory Data Analysis (EDA)** on the famous Titanic dataset.  
The goal is to analyze passenger data and uncover patterns and insights that influenced survival during the Titanic disaster.

The analysis includes:
- Data cleaning
- Handling missing values
- Statistical summaries
- Data visualization
- Survival pattern analysis

---

## Dataset Information

The dataset typically contains the following features:

- `PassengerId` – Unique ID for each passenger
- `Pclass` – Passenger class (1 = First, 2 = Second, 3 = Third)
- `Name` – Passenger name
- `Sex` – Gender
- `Age` – Age in years
- `SibSp` – Number of siblings/spouses aboard
- `Parch` – Number of parents/children aboard
- `Ticket` – Ticket number
- `Fare` – Passenger fare
- `Cabin` – Cabin number
- `Embarked` – Port of embarkation (C = Cherbourg, Q = Queenstown, S = Southampton)
- `Survived` – Survival (0 = No, 1 = Yes)

---

## Objectives

- Understand dataset structure and data types
- Identify and handle missing values
- Analyze survival rates based on:
  - Gender
  - Passenger class
  - Age
  - Fare
  - Family size
- Visualize relationships between variables
- Extract meaningful insights from the data

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Exploratory Data Analysis Steps

### Data Loading & Inspection
- Imported dataset
- Checked shape, columns, and data types
- Generated summary statistics

### Data Cleaning
- Handled missing values in:
  - Age
  - Cabin
  - Embarked
- Dropped unnecessary columns (if applicable)
- Treated categorical variables

### Univariate Analysis
- Distribution of Age
- Count of passengers by class
- Gender distribution
- Survival distribution

### Bivariate Analysis
- Survival vs Gender
- Survival vs Passenger Class
- Survival vs Age
- Survival vs Fare
- Survival vs Embarked

### Correlation Analysis
- Heatmap of numerical features
- Relationship strength between variables
<img width="712" height="601" alt="image" src="https://github.com/user-attachments/assets/889afcb9-524b-4f1d-9e96-a8076a990cf8" />

---

## Key Insights

Some major insights from the analysis:

- Females had a significantly higher survival rate than males.
- First-class passengers had better survival chances.
- Younger passengers had relatively higher survival rates.
- Higher ticket fares were generally associated with higher survival probability.
- Passengers traveling with small families had better survival rates than those alone or in very large families.
<img width="1790" height="1181" alt="image" src="https://github.com/user-attachments/assets/85ae0dd0-7fdd-47ee-b6f4-d0742d0f96c7" />

---


