**Diwali Sales Data Analysis**
This repository contains a Jupyter Notebook (.ipynb) and a dataset (Diwali Sales Data.csv) used for performing Exploratory Data Analysis (EDA) to derive insights from consumer purchasing behavior during the Diwali festival.

🚀 Project Overview
The objective of this project is to analyze transaction records to identify the strongest consumer segments. By examining variables like Gender, Age, State, and Occupation, we aim to understand which demographics contribute most to the total sales revenue.

📊 Key Insights (from the Analysis)
Gender: Females are the primary purchasers, exhibiting both higher frequency in orders and higher total purchasing power compared to men.

Age: The most active consumer segment belongs to the 26-35 years age group, specifically females.

Location: The top three states contributing to maximum sales and orders are Uttar Pradesh, Maharashtra, and Karnataka.

Occupation: Consumers working in IT, Healthcare, and Aviation sectors have the highest spending capacity.

🛠️ Tools & Libraries Used
Python: The core programming language.

Pandas: For data manipulation and cleaning.

NumPy: For numerical computations.

Matplotlib / Seaborn: For data visualization (Bar charts, Count plots, etc.).

📂 Data Cleaning Steps
To ensure the accuracy of the analysis, the following preprocessing steps were performed:

Removing Redundant Columns: Dropped empty columns like Status and unnamed1.

Handling Null Values: Identified and removed rows with null values (specifically in the Amount column).

Data Type Conversion: Converted the Amount column from float to integer for better calculation.

Renaming Columns: Changed Marital_Status to Shaadi for specific analysis requirements.

📈 Visualizations Included
The notebook includes several plots to support the findings:

Gender Distribution: Count of orders by gender.

Gender vs. Amount: Total spend by gender.

Age Group Analysis: Order counts across different age brackets, categorized by gender.

State-wise Sales: Top 10 states by total orders and revenue.

Occupational Spending: Analysis of which job sectors spend the most.
