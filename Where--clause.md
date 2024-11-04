-- Creating the modified Employees table
CREATE TABLE Employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(50) NOT NULL,
    job_title VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10, 2)
);

-- Inserting new data into Employees
INSERT INTO Employees (emp_id, emp_name, job_title, department, salary) VALUES
    (1, 'Alice', 'Software Engineer', 'IT', 80000.00),
    (2, 'Brian', 'Data Analyst', 'Data Science', 65000.00),
    (3, 'Catherine', 'Project Manager', 'Management', 90000.00),
    (4, 'David', 'UX Designer', 'Design', 55000.00),
    (5, 'Emily', 'Marketing Specialist', 'Marketing', 60000.00);

SELECT * FROM Employees;
![Screenshot_20241104-210615_Chrome](https://github.com/user-attachments/assets/7c37db8e-2958-48fe-81a8-ea57cf8a49f6)

SELECT * FROM Employees WHERE salary > 60000;
![Screenshot_20241104-210759_Chrome](https://github.com/user-attachments/assets/549b8025-468b-4983-adff-0664fe61a5a8)

SELECT * FROM Employees WHERE salary > 60000 AND job_title LIKE '%Engineer%';
![Screenshot_20241104-210906_Chrome](https://github.com/user-attachments/assets/1679bcc7-0515-4efc-88ab-13bdbbfac15b)

SELECT * FROM Employees WHERE emp_name = 'Alice' OR emp_name = 'David';
![Screenshot_20241104-211337_Chrome](https://github.com/user-attachments/assets/2135a923-20ab-4dff-a411-331b62dd88db)

SELECT * FROM Employees WHERE job_title IN ('Software Engineer', 'Data Analyst');
![Screenshot_20241104-211411_Chrome](https://github.com/user-attachments/assets/e45ac0fc-29db-4ad5-8d7c-90b0afc4f47a)

SELECT * FROM Employees WHERE job_title NOT IN ('UX Designer', 'Project Manager');
![Screenshot_20241104-211501_Chrome](https://github.com/user-attachments/assets/9721878a-f343-4971-be86-3cb97d7789f2)

UPDATE Employees SET salary = salary * 1.10 WHERE emp_name = 'Emily';

SELECT * FROM Employees WHERE emp_name = 'Emily';
![Screenshot_20241104-211546_Chrome](https://github.com/user-attachments/assets/31cdfaf3-13b2-43ed-b6af-bddc7c928a7d)

SELECT * FROM Employees WHERE emp_name LIKE 'C%';
![Screenshot_20241104-211546_Chrome](https://github.com/user-attachments/assets/63d8e7a5-3b70-480e-ab49-f89e97745020)
