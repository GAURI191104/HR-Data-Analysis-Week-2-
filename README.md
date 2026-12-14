HR Data Analysis

Project
Analyse HR data using Python to analyse various aspects related to employees such as age, salary, performance, training and whether employees have left the organisation (attrition).

Objectives
To undertake both descriptive and inferential analyses of data.

Investigate the data relating to employees.
Compare salaries and performance between different departments and by gender.
Investigate links between training, experience, salary and performance.
Investigate reasons for employee attrition.
Conduct statistical analysis to determine any associations between variables.
Produce graphs and reports to communicate results.
Data
There are 250 entries within the analysed data set. Information held includes:
Employee ID
Age
Department
Gender
Monthly salary (INR)
Years’ experience
Performance
Training hours (last year)
Projects Completed
Monthly Overtime Hours
Date joined
Attrition
Software
Python
Google Colab (or Jupyter Notebook)
Pandas
NumPy
Matplotlib
Seaborn
SciPy
Microsoft Excel
Analysis
Descriptive Statistics
Calculated mean, median, standard deviation, and minimum and maximum values. Analysed the spread of data for numerical variables.
Exploratory Analysis
Analysed:
Number of employees per department.
Salary.
Performance.
Employee information (split by gender).
Attrition (by department and gender).
Data Visualisation
Produced graphs to illustrate:
Age distribution.
Salary distribution.
Performance distribution.
Number of employees per department.
Salary (by department).
Performance (by gender).
Relationship between training hours and performance.
Correlations (heatmap).
Attrition (by department).
Attrition (by gender).
Inferential Statistics
Conducted a range of statistical analyses including;
Pearson’s correlation
Spearman’s correlation
One-way ANOVA
Kruskal-Wallis test
Mann-Whitney U test
Chi-squared test
Levene’s test
Shapiro-Wilk test
to investigate associations between key variables within the HR data set.
Results
There are 250 employees within this data set.
Average employee age is ~41.75 years.
Average monthly employee salary is ~Rs 82,900.
Average employee performance score is ~3.62.
Overall, 19.2% of employees have left the organisation.
Operations has the highest average salary of any department.
Sales has the highest average performance score.
No statistically significant link was found between training hours and performance.
Chi-squared analysis indicated that there was no statistically significant link between attrition and department. (Note: Salary – whilst showing a nominally significant difference between departments according to ANOVA analysis – did NOT meet the normality requirement and so care should be taken when interpreting these results.)
Project
```text

HR-Data-Analysis-Week-2/
│
├── README.md
├── data/
│   └── HR_Week2_Cleaned_Data.csv
│
├── notebook/
│   └── HR_Week2_Statistical_Analysis.ipynb
│
├── reports/
│   └── HR_Week2_HR_Data_Analysis_Report.docx
│
├── visualizations/
│   └── HR_Week2_Visualizations.zip
│
└── outputs/
└── HR_Week2_Statistical_Analysis.xlsx
```
How to execute
Clone (or download) this project.
Open the Jupyter Notebook (either in Google Colab or using Jupyter Notebook).
Upload (if necessary) the processed HR data file.
Install any libraries which are not already installed.
Execute the code in order within the Jupyter Notebook to re-create the analysis and graphs produced.
Summary
This project shows how Python can be used to analyse data relating to employees – including details on age, salary, performance, training and reasons for leaving (attrition).
It illustrates how data can be analysed (both graphically and statistically) to recognise trends within employee information – to then inform HR practice.
Gauri Shedge
Intern – HR Data Analyst
HR Data Analysis Project – Week 2
