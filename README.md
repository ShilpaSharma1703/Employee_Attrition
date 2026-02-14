mployee Attrition Analysis

## Project Overview

Employee attrition is a major challenge for organizations as it increases recruitment costs, reduces productivity, and impacts team morale.
This project analyzes employee data to identify the key drivers of attrition and provides data-driven business recommendations to improve employee retention.
The analysis is performed using **Python (Pandas, NumPy, Matplotlib)** and includes multiple visualizations to support insights.

## Problem Statement
The objective of this project is to:
- Identify the key factors contributing to employee attrition
- Determine which employee segments are most at risk
- Provide actionable HR recommendations
- Support findings using data visualizations


## 📊 Dataset Description

The dataset contains **500 employee records** with the following features:

| EmployeeID | Unique employee identifier |
| Age | Employee age |
| Gender | Male / Female |
| Department | HR, Sales, R&D |
| JobRole | Manager, Executive, Associate, Senior Executive |
| MonthlyIncome | Employee monthly salary |
| JobSatisfaction | Rating (1–4) |
| EnvironmentSatisfaction | Rating (1–4) |
| OverTime | Yes / No |
| YearsAtCompany | Total years worked |
| PerformanceRating | Rating (1–4) |
| Attrition | Yes / No (Target Variable) |


## 🔎 Exploratory Data Analysis

The following analyses were performed:

### 1️⃣ Overall Attrition Rate
Bar chart showing total number of employees who stayed vs left.

### 2️⃣ Attrition by Job Satisfaction
Analysis showing higher attrition among employees with low satisfaction levels.

### 3️⃣ Attrition by Overtime
Employees working overtime show increased resignation probability.

### 4️⃣ Attrition by Age Group
Younger employees (20–30 age group) demonstrate higher turnover.

### 5️⃣ Income Distribution by Attrition
Box plot analysis showing lower income groups experience higher attrition.


## 📈 Key Insights

- ✅ Low job satisfaction strongly correlates with higher attrition.
- ✅ Overtime significantly increases resignation risk.
- ✅ Younger employees are more likely to leave.
- ✅ Lower salary bands show higher turnover patterns.
- ✅ Performance rating alone does not guarantee retention.

Attrition is **multi-factor driven**, not dependent on a single variable.


##  Business Recommendations

Based on the analysis:

- Conduct regular employee engagement surveys.
- Monitor overtime workload to prevent burnout.
- Improve workplace environment satisfaction.
- Provide structured career growth paths.
- Review compensation strategy for lower income bands.
- Recognize and reward high performers beyond salary hikes.

---

## 🛠️ Technologies Used

- Python  
- Pandas  
- NumPy  
- Matplotlib  

---

## 🚀 How to Run the Project
1. Clone this repository
2. Install required libraries
3. Run the analysis file


## 📌 Conclusion

This project demonstrates how HR analytics can be leveraged to identify early warning signs of employee attrition.
By combining satisfaction metrics, compensation data, and demographic analysis, organizations can proactively reduce turnover and improve workforce stability.



