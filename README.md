# SQL-Assignment


CREATE TABLE employees_sample (
    employee_number      INTEGER PRIMARY KEY,
    first_name           VARCHAR(50),
    last_name            VARCHAR(50),
    gender               VARCHAR(10),
    department           VARCHAR(50),
    job_title            VARCHAR(100),
    hire_date            DATE,
    salary               INTEGER,
    employment_status    VARCHAR(20)
);

SELECT * 
FROM employees_sample
LIMIT 1;

SELECT *
FROM employees_sample
WHERE salary >= 120000;

SELECT *
FROM employees_sample
WHERE employee_number = 1005;

SELECT *
FROM employees_sample
WHERE department = "IT";

SELECT *
FROM employees_sample
WHERE department = "Finance" AND gender = "Female";

SELECT *
FROM employees_sample
WHERE salary >= 70000 AND salary <= 90000;

SELECT *
FROM employees_sample
WHERE employment_status != "Active";

SELECT *
FROM employees_sample
WHERE job_title LIKE '%Manager%';

SELECT *
FROM employees_sample
WHERE department IN ("Sales", "Marketing", "Operations");


SELECT *
FROM employees_sample
WHERE first_name LIKE "A%";

SELECT *
FROM employees_sample
WHERE gender = "MALE" AND department IN("Sales", "IT") AND hire_date > 2015-01-01 AND salary > 80000;




