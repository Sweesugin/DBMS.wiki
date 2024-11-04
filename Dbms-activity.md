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
