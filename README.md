# Salary-analysis
# Project 2 Analysis

## Introduction
I this project I set out to understand what skills top employers request and how to land more pay.

### Questions to Analyze

To understand the data science job market, I asked the following:

1. **Do more skills get you better pay?**
2. **What’s the salary for data jobs in different regions?**
3. **What are the top skills of data professionals?**
4. **What’s the pay for the top 10 skills?**

### Excel Skills Used

The following Excel skills were utilized for analysis:

- **Pivot Tables**
- **Pivot Charts**
- **DAX (Data Analysis Expressions)**
- **Power Query**
- **Power Pivot**

#### Data Jobs Dataset

The dataset used for this project contains real-world data science job information from 2023. The dataset is available via my Excel course, which provides a foundation for analyzing data using Excel.

It includes detailed information on:

- Job titles
- Salaries
- Locations
- Skills

## 1.Do more skills get you better pay?
 Skill: Power Query (ETL)
 Extract

I first used Power Query to extract the original data (data_salary_all.xlsx) and create two queries:  
- First one with all the data jobs information.  
- The second listing the skills for each job ID.  
After I cleaned the query and loaded it into tables. Below here you see the finalized query's before loading, ready to be analysized.

Salary_jobs_all  
<img width="1916" height="649" alt="2_Project_Analysis_Screenshot3" src="https://github.com/user-attachments/assets/ddd34674-6631-41a0-84a4-249b5a788d5f" />  
Salary_jobs_skills  
<img width="1914" height="702" alt="2_Project_Analysis_Screenshot4" src="https://github.com/user-attachments/assets/a2a64745-6ea0-453e-b664-46dc732a6370" />  


#### Analysis
Used Pivot tables to analyze the newly made data and created an Scatter chart to have an overview on the data roles and where they place temselves in this criteria.  

<img width="446" height="257" alt="Screenshot 2026-12-18 073040" src="https://github.com/user-attachments/assets/f0f94acb-985c-4c7e-b0b5-34e3c31733fc" />  


Roles that require fewer skills, like Business Analyst, tend to offer lower salaries, suggesting that more specialized skill sets command higher market value.

## 2️.What’s the salary for data jobs in different regions?

### Skills: PivotTables & DAX

#### Pivot Table

- I created a PivotTable using the Data Model I created with Power Pivot and added new measure to calculate the median salary for United States jobs.
    ```
    =CALCULATE(
        MEDIAN(data_jobs_all[salary_year_avg]),
        data_jobs_all[job_country] = "United States")
    ```

#### DAX

- To calculate the median year salary I used DAX.

    ```
    Median Salary := MEDIAN(data_jobs_all[salary_year_avg])
    ```

### 📊 Analysis

In this PivotTable below you'll see that most jobs are pretty aligned with their median salaries with some exceptions some engineer jobs of Cloud, Machine learning and software. In these cases you're better of working in USA. The median salary filter can make this first row different in however one might set it.  
<img width="571" height="188" alt="Screenshot 2026-12-18 095736" src="https://github.com/user-attachments/assets/5e3e7803-a796-4f5a-b0e6-8b81f10987d9" />  


## 3.What are the top skills of data professionals?

### Skill: Power Pivot

#### Power Pivot

I created a data model by integrating the `data_jobs_all` and `data_jobs_skills` tables into one model. Since I had already cleaned the data using Power Query; Power Pivot created a relationship between these two tables.

Created a relationship between my two tables using the `job_id` column.
<img width="421" height="395" alt="Screenshot 2026-12-18 101054" src="https://github.com/user-attachments/assets/dfb1d2b5-c5da-4572-8a7a-10639c522c36" />

### 📊Analysis

To analyze these skills and which ones are the top skills it depends on what Science role you are looking for. The applied filter Shows SQL are  Python mostly used in general. Below i''l demonstrate this showing 3 different filters.
<img width="347" height="211" alt="Screenshot 2026-12-18 101152" src="https://github.com/user-attachments/assets/d074281a-9eda-431c-8d52-fa3602589a6c" />

