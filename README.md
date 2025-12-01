# ShrikantBalakrishanan_SQL_Task2
Task 2 Project: Employee Payroll Management System (MySQL) Objective: Design and implement an employee payroll system to store, manage, and analyze salary data.
Objective:
Design and implement an employee payroll system to store, manage, and analyze
salary data.
The project will include the following tasks:
Database Setup:
Create a database named payroll_database.
Create a table employees with columns: EMPLOYEE_ID (integer), NAME (text),
DEPARTMENT (text), EMAIL (text), PHONE_NO (numeric), JOINING_DATE (date), SALARY
(numeric), BONUS (numeric), TAX_PERCENTAGE (numeric).

-- Task 2
-- Project: Employee Payroll Management System (MySQL)

-- DROP DATABASE Capestone;					-- Drop Database (Optional)
CREATE DATABASE Capestone; 					-- Create Database 	
USE Capestone;

CREATE TABLE employees(EMPLOYEE_ID int, NAME varchar(25), 		-- Create Table employees
DEPARTMENT varchar(25), EMAIL varchar(25), PHONE_NO INT, JOINING_DATE Date,
SALARY INT, BONUS INT, TAX_PERCENTAGE float);

INSERT INTO employees (EMPLOYEE_ID, NAME,						-- Insert data into table employees
DEPARTMENT, EMAIL , PHONE_NO , JOINING_DATE,
SALARY, BONUS, TAX_PERCENTAGE)
VALUES 
    (1,'Liana','HR','Liana@gmail.com',2344580,'2021-07-15',45000,3100,15.00),
    (2,'Damon','IT','Damon@hotmail.com',6321567,'2025-11-10',98000,7500,30.00),
    (3,'Aria','Finance','Aria@rediffmail.com',0937245,'2022-03-12',61000,5300,20.00),
    (4,'Felix','Sales','Felix@gmail.com',3829532,'2023-06-08',37000,2200,10.00),
    (5,'Sienna','Sales','Sienna@yahoo.com',8373528,'2024-05-03',34000,2200,5.00),
    (6,'Abdul','IT','Abdul@yahoo.com',9532235,'2021-11-19',98000,8600,30.00),
    (7,'Rahul','HR','Rahul@gmail.com',9825376,'2023-07-22',42000,3500,12.00),
    (8,'Talia','HR','Talia@yahoo.com',5689321,'2024-01-27',42000,3400,12.00),
    (9,'Kate','Executive','Kate@hotmail.com',4253853,'2022-11-20',136000,18000,40.00),
    (10,'Cyrus','Finance','Cyrus@hotmail.com',7625421,'2023-12-10',62100,5400,20.00);
    
Select * from employees;								-- Display table employees 

-- Payroll Queries:
-- a) Retrieve the list of employees sorted by salary in descending order

Select Name,SALARY from employees Order by SALARY desc;

-- ----------------------------------------------------------------------------------
-- b) Find employees with a total compensation (SALARY + BONUS) greater than $100,000.

Select Name, SALARY + BONUS AS TOTAL_SALARY from employees where SALARY + BONUS > 100000;

-- ------------------------------------------------------------------------------------
-- c) Update the bonus for employees in the ‘Sales’ department by 10%.

UPDATE Employees
SET BONUS = BONUS + BONUS*10/100
WHERE DEPARTMENT='Sales';
 Select Name,Department, BONUS from employees; 
-- ------------------------------------------------------------------------------------
-- d) Calculate the net salary after deducting tax for all employees.

Select Name, SALARY, SALARY - (SALARY * TAX_PERCENTAGE/100) AS Net_Salary from employees; 
-- ------------------------------------------------------------------------------------
-- e) Retrieve the average, minimum, and maximum salary per department.

Select Department, avg(SALARY),Min(SALARY), max(SALARY)  from employees group by DEPARTMENT;

-- -----------------------------------------------------------------------------------------------
-- Advanced Queries:
-- a) Retrieve employees who joined in the last 6 months

SELECT Name, JOINING_DATE
FROM employees
WHERE JOINING_DATE >= DATE_SUB(CURDATE(), INTERVAL 6 MONTH);

-- ----------------------------------------------------------------------------------------------
-- b) Group employees by department and count how many employees each has

Select Department, Count(*) AS NoOfEmployees from employees group by Department;

-- -------------------------------------------------------------------------------------------------
-- c) Find the department with the highest average salary

Select Department, avg(SALARY) from employees group by Department ORDER BY avg(SALARY) DESC LIMIT 1;

-- ------------------------------------------------------------------------------------------------
-- d) Identify employees who have the same salary as at least one other employee.

Select Name, Salary from employees 
WHERE
Salary IN(Select Salary from employees 
group by SALARY having count(salary)>1);


