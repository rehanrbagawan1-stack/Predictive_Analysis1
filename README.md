## Indian Employee Data Analysis

This repository contains an exploratory data analysis (EDA) project focusing on a dataset of Indian employees. The analysis is performed using a Jupyter Notebook and leverages standard Python data science libraries like Pandas and NumPy.



# Dataset Overview

The project loads data from a CSV file named `Indian_Employee_Data.csv`. The dataset consists of 49 total entries and includes 15 distinct columns capturing various employee details:

* Employee_ID: Unique alphanumeric identifier for each employee.


* Name: Full name of the employee.


* Age: Employee's age.


* Gender: Employee's gender (e.g., Male, Female).


* **Department: The corporate department where the employee works.


* Position: Employee's specific job title.


* Salary: Employee's financial compensation.


* Experience_Years: Total years of professional experience.


* City: Work location city.


* State: Work location state.


* Education: Highest educational qualification.


* Performance_Rating: Quantitative score evaluating the employee's performance.


* Joining_Date: The date the employee was hired.


* Projects_Completed: Total number of projects successfully finished.


* Overtime_Hours: Total extra hours worked.


# Project Workflow

The notebook executes a step-by-step investigation of the employee data:

Data Ingestion: Imports the raw CSV file into a Pandas DataFrame.


  Data Preview: Displays the top and bottom five rows (`head` and `tail`) to verify correct loading and inspect structural formatting.


  Schema Evaluation: Uses the `info()` method to output data types, column names, and memory usage details.


  Missing Value Detection: Calculates the total sum of null (`NaN`) values for every column in the dataset.


  Statistical Description: Generates core statistical metrics (mean, standard deviation, min, max, and quartiles) for numerical columns.


  Specific Column Audits: Isolates and checks missing values specifically across the Name, Department, and Salary columns.


  Data Visualization: Uses the Seaborn library to plot the distribution of employees across various departments.


# Data Anomalies & Observations

During the execution of this notebook, a few important data quality issues were uncovered that require cleaning in future iterations:
Infinite Values: The dataset contains anomalous `inf` (infinite) values in key numerical columns. Because of this, calculating the mean and maximum values for the `Salary`, `Experience_Years`, `Projects_Completed`, and `Overtime_Hours` features results in an output of `inf`.

Incomplete Records: Several columns have missing data. Most notably, the `Salary` column is missing 5 records, and the `Performance_Rating` column is missing 4 records.

Syntax Deprecation: The visualization cell triggers a Future Warning from Seaborn. The `barplot` syntax requires assigning the `x` variable to `hue` when using a `palette` to prevent errors in future library versions.


#Requirements

To execute this notebook, ensure you have the following Python libraries installed in your environment:

* pandas
* numpy
* seaborn
* matplotlib

How to Use

1. Clone this repository to your local workspace.
2. Ensure the `Indian_Employee_Data.csv` file is located in the same root directory as the Jupyter Notebook.
3. Open the notebook and run the cells sequentially from top to bottom.
