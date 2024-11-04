1.
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    department VARCHAR(50),
    salary DECIMAL(10, 2),
    hire_date DATE
);
INSERT INTO employees (employee_id, first_name, last_name, department, salary, hire_date)
VALUES 
    (1, 'Alice', 'Johnson', 'IT', 62000, '2021-02-15'),
    (2, 'Bob', 'Lee', 'HR', 77000, '2020-04-10'),
    (3, 'Charlie', 'Green', 'IT', 68000, '2022-05-25'),
    (4, 'Diana', 'Wright', 'Sales', 52000, '2019-06-20'),
    (5, 'Ethan', 'Brown', 'HR', 82000, '2021-07-01');
SELECT * FROM employees;
![Screenshot_20241104-124429_Chrome](https://github.com/user-attachments/assets/5aaad98d-66db-4503-a2aa-3a0faea9e824)
2.
SELECT * FROM employees
WHERE department = 'IT';
![Screenshot_20241104-124902_Chrome](https://github.com/user-attachments/assets/395480fd-a805-45a7-940e-41bd41196bf7)
3.
SELECT * FROM employees
WHERE salary > 70000;
![Screenshot_20241104-125019_Chrome](https://github.com/user-attachments/assets/66a32b65-2d36-49f8-880a-6b72f2c5d224)
4.
SELECT AVG(salary) AS average_salary FROM employees;
![Screenshot_20241104-125147_Chrome](https://github.com/user-attachments/assets/00438b4f-9149-4735-8a8e-cf4054f0f8f3)
5.
SELECT department, SUM(salary) AS total_salary
FROM employees
GROUP BY department;
![Screenshot_20241104-125438_Chrome](https://github.com/user-attachments/assets/377fa4bc-4e46-4734-829b-56bf16056db1)
6.
SELECT * FROM employees
WHERE hire_date > '2020-01-01';
![Screenshot_20241104-125642_Chrome](https://github.com/user-attachments/assets/17ce0503-a34a-4b17-9313-20921eb447b5)
7.
SELECT department, COUNT(employee_id) AS employee_count
FROM employees
GROUP BY department;
![Screenshot_20241104-125758_Chrome](https://github.com/user-attachments/assets/816341de-7f77-4a8e-8fe3-b20abe66fa08)

8.
SELECT department, MAX(salary) AS highest_salary
FROM employees
GROUP BY department;
![Screenshot_20241104-130039_Chrome](https://github.com/user-attachments/assets/720ff296-bac0-4ceb-a40f-327e6cde8371)
9.
SELECT * FROM employees
ORDER BY salary DESC;
![Screenshot_20241104-130221_Chrome](https://github.com/user-attachments/assets/b33632be-0630-451e-ade1-7a6d9f7398fc)
10.
SELECT * FROM employees
WHERE first_name LIKE 'A%';
![Screenshot_20241104-130320_Chrome](https://github.com/user-attachments/assets/fcd29e49-f9dd-4634-ae79-ae1a6253967e)
11.
SELECT * FROM employees
WHERE salary BETWEEN 60000 AND 80000;
![Screenshot_20241104-130906_Chrome](https://github.com/user-attachments/assets/096e86ec-7398-4225-b08f-b6dde375eb0d)
12.
SELECT * FROM employees
ORDER BY last_name ASC;
