# Titanic EDA Analysis (Task-2)

## Objective
To perform Exploratory Data Analysis (EDA) on the Titanic dataset to understand data distribution, detect missing values, and identify patterns.

---

## Tools Used
- Python
- Pandas
- Matplotlib
- Seaborn

---

## Steps Performed
1. Loaded the dataset
2. Checked dataset structure using info()
3. Generated summary statistics using describe()
4. Identified missing values
5. Created visualizations:
   - Histograms
   - Boxplots
   - Correlation heatmap
   - Pairplot
6. Analyzed relationships between features

---

## Missing Values Analysis
- Age column has missing values → can be filled using median
- Cabin column has many missing values → can be dropped
- Embarked has few missing values → can be filled using mode

(Note: Only analysis is done, no heavy preprocessing as per task instructions.)

---

## Key Insights
- Survival rate is around 38%
- Female passengers have higher survival rate than males
- Passengers in 1st class have better survival chances
- Fare feature contains outliers
- Most passengers belong to 3rd class
- Age distribution is approximately normal

---

## Files in Repository
- Task2_EDA_Titanic.ipynb → Google colab with full analysis
- Titanic-Dataset.csv → Dataset used

---

## Conclusion
EDA helped in understanding the dataset, identifying missing values, detecting outliers, and discovering important patterns useful for machine learning.

