IBM HR Analytics – Employee Attrition Analysis

Dataset:
IBM HR Analytics Employee Attrition Dataset
🔗 https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset

This project analyzes employee attrition patterns to understand why employees leave and what factors contribute most to attrition.

🛠️ Tools & Libraries

Python

Pandas

NumPy

Matplotlib

Seaborn

📂 Dataset Overview

The dataset contains employee information such as:

Age, Gender, Education, EducationField

Department, JobRole

MonthlyIncome, YearsAtCompany

WorkLifeBalance, Attrition

📌 Load Dataset
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

df = pd.read_csv("WA_Fn-UseC_-HR-Employee-Attrition.csv")

Q1. How many employees are currently in the company?
total_employees = df.shape[0]


📊 Answer: Total rows represent current and former employees.

Q2. Total number and percentage of employees who left
attrition_count = df[df["Attrition"] == "Yes"].shape[0]
attrition_percentage = (attrition_count / total_employees) * 100


📊 Answer: Shows attrition impact on workforce.

Q3. Average age, income, and years of service
df[["Age", "MonthlyIncome", "YearsAtCompany"]].mean()

Q4. Department with the highest attrition rate
(df.groupby("Department")["Attrition"]
 .value_counts(normalize=True)
 .unstack()["Yes"] * 100)

Q5. Does attrition differ by gender?
df.groupby("Gender")["Attrition"].value_counts(normalize=True)

Q6. Are younger employees leaving more often?
df.groupby("Attrition")["Age"].mean()


📊 Insight: Lower average age for attrition = Yes indicates younger employees leave more.

Q7. Does experience link with attrition?
df.groupby("Attrition")["YearsAtCompany"].mean()

Q8. Is attrition more common among lower salaries?
df.groupby("Attrition")["MonthlyIncome"].mean()

Q9. Average salary in each department
df.groupby("Department")["MonthlyIncome"].mean()

Q10. Correlation between YearsAtCompany and MonthlyIncome
df[["YearsAtCompany", "MonthlyIncome"]].corr()

Q11. Do higher education levels earn more?
df.groupby("Education")["MonthlyIncome"].mean()

Q12. Distribution across Age, Gender, EducationField
sns.histplot(df["Age"])
sns.countplot(x="Gender", data=df)
sns.countplot(y="EducationField", data=df)

Q13. Most common job roles & attrition by role
df["JobRole"].value_counts()

df.groupby("JobRole")["Attrition"].value_counts(normalize=True)

Q14. Attrition trend identification

📊 Observed Trends:

Higher attrition among:

Younger employees

Lower income groups

Employees with fewer years at company

Certain job roles (e.g., Sales, Lab Technicians)

Q15. Top 3 factors contributing to attrition (Correlation)
df["AttritionNum"] = df["Attrition"].map({"Yes":1, "No":0})

corr = df.corr(numeric_only=True)["AttritionNum"].sort_values(ascending=False)
corr.head(3)

Q16. Average tenure: Left vs Stayed
df.groupby("Attrition")["YearsAtCompany"].mean()

Q17. Work-Life Balance vs Attrition
df.groupby("WorkLifeBalance")["Attrition"].value_counts(normalize=True)


📊 Insight: Poor work-life balance increases attrition likelihood.

Q18. Outliers in Salary or Age
sns.boxplot(x=df["MonthlyIncome"])
sns.boxplot(x=df["Age"])


📊 Insight: Extreme salary or age values may require HR review.

🎯 Key Insights Summary

Attrition rate is significant among younger, low-income employees

Sales and technical roles face higher attrition

Experience and salary reduce attrition risk

Work-life balance strongly influences retention

👨‍💻 Author

Name: Faizan Bhat
Domain: Data Analytics / HR Analytics
Skills: Python, Pandas, Seaborn, EDA
