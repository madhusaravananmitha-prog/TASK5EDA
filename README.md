# Titanic Dataset - Exploratory Data Analysis (EDA)

## Project Overview

This project performs Exploratory Data Analysis (EDA) on the Titanic dataset using Python. The objective is to analyze passenger information and identify patterns, trends, relationships, and factors that influenced survival during the Titanic disaster.

## Objective

* Understand the structure of the dataset.
* Analyze missing values and data distributions.
* Explore relationships between passenger attributes and survival.
* Visualize trends using statistical and graphical techniques.
* Derive meaningful insights from the dataset.

## Tools and Libraries Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## Dataset Information

The dataset contains information about 891 passengers, including:

* Passenger ID
* Survival Status
* Passenger Class
* Name
* Gender
* Age
* Number of Siblings/Spouses Aboard
* Number of Parents/Children Aboard
* Ticket Number
* Fare
* Cabin
* Embarkation Port

## EDA Process

### 1. Data Loading and Inspection

* Loaded the dataset using Pandas.
* Examined dataset structure using `.head()`, `.info()`, and `.describe()`.

### 2. Missing Value Analysis

* Identified missing values in Age, Cabin, and Embarked columns.
* Determined the extent of missing data.

### 3. Univariate Analysis

* Analyzed distributions of Age and Fare.
* Visualized categorical features such as Gender and Passenger Class.

### 4. Bivariate Analysis

* Examined Survival vs Gender.
* Examined Survival vs Passenger Class.
* Analyzed Age and Fare relationships with Survival.

### 5. Correlation Analysis

* Generated a heatmap to identify correlations among numerical features.
* Explored pairwise relationships using pairplots.

### 6. Outlier Detection

* Used boxplots to identify outliers in Age and Fare.

## Visualizations Created

* Count Plots
* Histograms
* Boxplots
* Scatter Plots
* Correlation Heatmap
* Pairplot

## Key Findings

1. The dataset contains 891 passenger records and 12 features.
2. Missing values are present in Age, Cabin, and Embarked columns.
3. More passengers died than survived.
4. Female passengers had a significantly higher survival rate than male passengers.
5. First-class passengers had the highest survival rate.
6. Third-class passengers experienced the highest number of fatalities.
7. Most passengers were between 20 and 40 years old.
8. Fare distribution is highly skewed with several high-value outliers.
9. Passengers who paid higher fares generally had better survival chances.
10. Passenger Class and Fare showed strong relationships with survival outcomes.

## Conclusion

The exploratory analysis revealed that gender, passenger class, and fare were major factors influencing survival on the Titanic. Female passengers and first-class travelers had higher survival rates, while third-class passengers faced greater risk. The project demonstrates how EDA can uncover valuable insights through statistical summaries and data visualization.

## Outcome

This project helped develop skills in:

* Data Cleaning and Inspection
* Statistical Analysis
* Data Visualization
* Pattern Recognition
* Insight Generation
* Exploratory Data Analysis (EDA)

---

**Author:** Madhumitha S
**Project:** Titanic Dataset - Exploratory Data Analysis (EDA)
