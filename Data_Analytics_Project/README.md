# Student Performance Analytics using Python

##  Project Overview

Student Performance Analytics - is a Python-based data analytics project that analyzes student academic and demographic data stored in a CSV file.

The project uses Pandas for data loading, data analysis, filtering, grouping, aggregation, and SQL-like operations. 
Matplotlib is used to create meaningful visualizations for understanding student performance, attendance, gender distribution, city-wise student count, and course-wise fee collection.

The project is designed to demonstrate practical - Data Analytics using Python, Pandas, and Matplotlib.

##  Objectives

The main objectives of this project are:

- Load student data from a CSV file.
- Perform basic dataset exploration.
- Identify missing values.
- Analyze students based on different courses.
- Calculate average marks and attendance.
- Analyze student distribution by city and gender.
- Identify top-performing students.
- Identify students with low attendance.
- Analyze course-wise fee collection.
- Generate a complete course-wise analytics report.
- Create graphical visualizations for better understanding of the data.

## Technologies Used

| Technology   | Purpose                           
| ------------ | --------------------------------- 
| Python       | Programming Language              
| Pandas       | Data Loading, Cleaning & Analysis 
| Matplotlib   | Data Visualization                
| CSV          | Dataset Storage                   
| Git & GitHub | Version Control & Project Hosting 


## Project Structure
---
```

Student-Performance-Analytics/
│
├── Marvellousstudent.csv
│
├── StudentPerformanceAnalytics.py
│
├── README.md
│
├── requirements.txt
│
└── Screenshots/
    ├── dataset_loaded.png
    ├── basic_information.png
    ├── course_wise_analysis.png
    ├── gender_distribution.png
    ├── attendance_analysis.png
    ├── fees_collection.png
    └── marks_distribution.png

```
---    

## Dataset Information

The project uses a CSV dataset named:

Marvellousstudent.csv

The dataset contains student-related information such as:

- `StudentID` – Unique student identifier
- `Name` – Student name
- `Course` – Enrolled course
- `City` – Student city
- `Gender` – Student gender
- `Batch` – Student batch
- `Marks` – Student marks
- `Attendance` – Student attendance percentage
- `FeesPaid` – Fees paid by the student

## 2. Basic Dataset Analysis

The project displays:

- Complete dataset
- First 5 records
- Dataset shape
- Column names
- Dataset information
- Missing values

## Project Workflow 

CSV Dataset
     │
     ▼
Load Dataset using Pandas
     │
     ▼
Basic Dataset Exploration
     │
     ├── Shape
     ├── Columns
     ├── Data Types
     └── Missing Values
     │
     ▼
Data Analysis
     │
     ├── Course Analysis
     ├── Marks Analysis
     ├── Attendance Analysis
     ├── City Analysis
     ├── Gender Analysis
     └── Fees Analysis
     │
     ▼
SQL-Like Operations using Pandas
     │
     ▼
Generate Analytics Report
     │
     ▼
Create Visualizations using Matplotlib
     │
     ▼
Insights from Student Data

## How to Run

Make sure `Marvellousstudent.csv` is present in the project directory.

Run the Python program:

python StudentPerformanceAnalytics.py

## The program will:

1. Load the CSV dataset.
2. Display dataset information.
3. Perform analytical operations.
4. Generate the course-wise analytics report.
5. Display multiple visualizations.

## Key Pandas Operations Demonstrated

- `read_csv()`
- `head()`
- `shape`
- `columns`
- `info()`
- `isnull()`
- `groupby()`
- `count()`
- `mean()`
- `max()`
- `min()`
- `agg()`
- `filtering`
- `sort_values()`


