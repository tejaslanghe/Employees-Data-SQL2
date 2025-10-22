# 💼Employee Database SQL Project

## 📝Project Overview
This project demonstrates **SQL queries on an employee database** using MySQL. It covers **basic SELECT statements, aggregate functions, window functions, and Common Table Expressions (CTEs)**.  

It is designed to practice **data retrieval, filtering, aggregation, ranking, and analysis** on a real-world employee dataset.

---

## 🛠Technologies Used
- **Database:** MySQL  
- **Tools:** MySQL Workbench / phpMyAdmin / Any SQL IDE  
- **Skills Demonstrated:**  
  - SELECT statements and filtering (WHERE, LIKE)  
  - Sorting and limiting results (ORDER BY, LIMIT)  
  - Aggregate functions (COUNT, AVG, MAX)  
  - Window functions (ROW_NUMBER, RANK)  
  - Common Table Expressions (CTEs)  
  - Identifying duplicates and data analysis  

---

## ⚡SQL Queries

### Retrieve all employee records
```sql
SELECT * FROM employees;
```

### 2nd Highest Salary
```sql
SELECT First_Name, Last_Name, Monthly_Salary
FROM employees
ORDER BY Monthly_Salary DESC
LIMIT 1 OFFSET 1;
```

### Employee & Department Information
```sql
SELECT First_Name, Last_Name, Department FROM employees;
```

### Employee Name & Monthly Salary
```sql
SELECT First_Name, Last_Name, Monthly_Salary FROM employees;
```

### Employee Name & Annual Salary
```sql
SELECT First_Name, Last_Name, 12*Monthly_Salary AS Annual_Salary FROM employees;
```

### Employees Working in Egypt
```sql
SELECT First_Name, Last_Name, Country FROM employees WHERE Country = 'Egypt';
```

### Employees in IT with Salary > 3000
```sql
SELECT First_Name, Last_Name, Department, Monthly_Salary
FROM employees
WHERE Department = 'IT' AND Monthly_Salary > 3000;
```

### Employees Working > 3 Years
```sql
SELECT First_Name, Last_Name, Years
FROM employees
WHERE Years > 3;
```

### Employees Joined Before 30th June 2017 or After 31st Dec 2019
```sql
SELECT First_Name, Last_Name, Start_Date
FROM employees
WHERE Start_Date < '2017-06-30'
   OR Start_Date > '2019-12-31';
```

### Employees with Second Alphabet 'A'
```sql
SELECT * FROM employees WHERE First_Name LIKE '_a%';
```

### Maximum Salary
```sql
SELECT MAX(Monthly_Salary) FROM employees;
Average Salary
```
```sql
Copy code
SELECT AVG(Monthly_Salary) FROM employees;
```

### Count Employees by Department
```sql
SELECT Department, COUNT(*) AS Total_Employee
FROM employees
GROUP BY Department;
```

### Average Salary by Country
```sql
SELECT Country, AVG(Monthly_Salary) AS avg_salary
FROM employees
GROUP BY Country;
```

### Window Functions - ROW_NUMBER and RANK
```sql

SELECT First_Name, Last_Name, Monthly_Salary,
       ROW_NUMBER() OVER (ORDER BY Monthly_Salary DESC) AS row_num
FROM employees;
```
```sql
SELECT First_Name, Last_Name, Annual_Salary,
       ROW_NUMBER() OVER (ORDER BY Annual_Salary DESC) AS row_num
FROM employees;
```
```sql
SELECT First_Name, Last_Name, Monthly_Salary,
       RANK() OVER (ORDER BY Monthly_Salary DESC) AS rank_num
FROM employees;
```

### Common Table Expression (CTE) - Above Average Salary
```sql
WITH avg_mon_salary_cte AS (
    SELECT AVG(Monthly_Salary) AS avg_mon_salary FROM employees
)
SELECT First_Name, Last_Name, Monthly_Salary
FROM employees, avg_mon_salary_cte
WHERE employees.Monthly_Salary > avg_mon_salary_cte.avg_mon_salary;
```

### Find Duplicate Employee Names
```sql
SELECT First_Name, COUNT(*)
FROM employees;
GROUP BY First_Name
HAVING COUNT(*) > 1;
```
