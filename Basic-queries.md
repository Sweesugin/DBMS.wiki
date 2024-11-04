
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
![Screenshot_20241104-130906_C
![Screenshot_20241104-131112_Chrome](https://github.com/user-attachments/assets/bd3588ec-a450-409d-ad29-37f2cd7fb743)
hrome](https://github.com/user-attachments/assets/096e86ec-7398-4225-b08f-b6dde375eb0d)
12.
SELECT * FROM employees
ORDER BY last_name ASC;
![Screenshot_20241104-131112_Chrome](https://github.com/user-attachments/assets/2a06af8e-9c0c-4a34-b129-36dabef1fd6b)
13.
SELECT COUNT(employee_id) AS total_employees FROM employees;
![Screenshot_20241104-132849_Chrome](https://github.com/user-attachments/assets/0c9c40fc-4838-4e8b-9caf-cd9b527638fa)
14.
SELECT MIN(salary) AS lowest_salary
FROM employees
WHERE department = 'HR';
![Screenshot_20241104-133234_Chrome](https://github.com/user-attachments/assets/68658848-5aab-4355-affa-9ca96bc71170)
15.
SELECT * FROM employees
WHERE hire_date LIKE '2021%';
![Screenshot_20241104-133444_Chrome](https://github.com/user-attachments/assets/13b533d0-9c49-4a07-a33b-75dd8fe69876)
16.
SELECT department, AVG(salary) AS average_salary
FROM employees
GROUP BY department;
![Screenshot_20241104-133627_Chrome](https://github.com/user-attachments/assets/77e2bc38-6cad-4926-94c3-3a05129291c7)
17.
SELECT * FROM employees
WHERE first_name LIKE '%e';
18.
SELECT * FROM employees
WHERE salary < (SELECT AVG(salary) FROM employees);
![Screenshot_20241104-133752_Chrome](https://github.com/user-attachments/assets/78f3dd10-283c-4dfa-b74f-fe47af6565b1)
19.
SELECT * FROM employees
ORDER BY hire_date DESC;
![Screenshot_20241104-134840_Chrome](https://github.com/user-attachments/assets/32634777-861f-457b-8a80-e0ec01e359f7)
20.
SELECT * FROM employees
WHERE last_name LIKE '%o%';
![Screenshot_20241104-134941_Chrome](https://github.com/user-attachments/assets/a54b16f9-cc21-47ef-8ce4-54b133ae5d01)
21.
SELECT * FROM employees
WHERE salary < (SELECT salary FROM employees ORDER BY salary LIMIT 1 OFFSET (SELECT COUNT(*) / 2 FROM employees));
![Screenshot_20241104-135744_Chrome](https://github.com/user-attachments/assets/3147b1e5-fbc5-4991-bbf5-ce62fe60e34d)
22.
SELECT * FROM employees
ORDER BY hire_date ASC
LIMIT 1;
![Screenshot_20241104-135914_Chrome](https://github.com/user-attachments/assets/aa56e9f4-2da4-4801-8afc-e4d7dda67a6d)
23.
SELECT * FROM employees
WHERE LENGTH(first_name) = 5 OR LENGTH(last_name) = 5;
![Screenshot_20241104-140051_Chrome](https://github.com/user-attachments/assets/97501edc-9893-4fd6-b34e-920e203fc832)
24.
SELECT MAX(salary) - MIN(salary) AS salary_difference FROM employees;
![Screenshot_20241104-140227_Chrome](https://github.com/user-attachments/assets/091b5224-b41f-4386-8cba-19039f6b23f2)
25.
SELECT * FROM employees
ORDER BY department, salary DESC;
![Screenshot_20241104-140331_Chrome](https://github.com/user-attachments/assets/895e4d40-df04-4859-a565-3e90aa1da846)

26.
CREATE TABLE HospitalManagement (
    Patient_ID INT PRIMARY KEY,
    Patient_Name VARCHAR(50),
    Doctor_Name VARCHAR(50),
    Treatment VARCHAR(50),
    Treatment_Cost DECIMAL(10, 2),
    Admission_Date DATE,
    Discharge_Date DATE,
    Room_Number VARCHAR(10),
    Status VARCHAR(20)
);
INSERT INTO HospitalManagement (Patient_ID, Patient_Name, Doctor_Name, Treatment, Treatment_Cost, Admission_Date, Discharge_Date, Room_Number, Status) 
VALUES
(101, 'John Smith', 'Dr. Emily Turner', 'Cardiac Surgery', 15000.00, '2024-09-10', '2024-09-20', '201', 'Discharged'),
(102, 'Alice Johnson', 'Dr. Mark Evans', 'Orthopedic Surgery', 10000.00, '2024-08-05', '2024-08-18', '102', 'Discharged'),
(103, 'Robert Brown', 'Dr. Sarah Collins', 'Neurology Checkup', 2500.00, '2024-10-01', '2024-10-02', 'OPD-15', 'Completed'),
(104, 'Linda Wilson', 'Dr. Henry Mitchell', 'Chemotherapy', 8000.00, '2024-07-20', '2024-07-30', '305', 'Discharged'),
(105, 'Michael Davis', 'Dr. Emily Turner', 'Cardiology Checkup', 1500.00, '2024-10-05', '2024-10-05', 'OPD-02', 'Completed'),
(106, 'Sarah Miller', 'Dr. Laura Robinson', 'Pediatric Surgery', 7500.00, '2024-09-15', '2024-09-25', '402', 'Discharged'),
(107, 'James Wilson', 'Dr. Mark Evans', 'Fracture Treatment', 3200.00, '2024-08-10', '2024-08-15', '205', 'Discharged'),
(108, 'Karen Garcia', 'Dr. Sarah Collins', 'MRI Scan', 1200.00, '2024-10-03', '2024-10-03', 'Radiology-1', 'Completed'),
(109, 'David Martinez', 'Dr. Laura Robinson', 'Vaccination', 200.00, '2024-10-15', '2024-10-15', 'OPD-08', 'Completed'),
(110, 'Jessica Lee', 'Dr. Henry Mitchell', 'Radiation Therapy', 9000.00, '2024-09-22', '2024-10-05', '309', 'Discharged');
![Screenshot_20241104-142811_Chrome](https://github.com/user-attachments/assets/7aa91294-015a-48c6-9855-42e421f4169e)
CREATE TABLE Doctors (
    Doctor_ID INT PRIMARY KEY,
    Doctor_Name VARCHAR(50),
    Specialization VARCHAR(50),
    Contact_Number VARCHAR(15)
);
INSERT INTO Doctors (Doctor_ID, Doctor_Name, Specialization, Contact_Number) 
VALUES
(201, 'Dr. Emily Turner', 'Cardiology', '555-1234'),
(202, 'Dr. Mark Evans', 'Orthopedics', '555-5678'),
(203, 'Dr. Sarah Collins', 'Neurology', '555-8765'),
(204, 'Dr. Henry Mitchell', 'Oncology', '555-4321'),
(205, 'Dr. Laura Robinson', 'Pediatrics', '555-6789');
SELECT * FROM Doctors;
![Screenshot_20241104-144521_Chrome](https://github.com/user-attachments/assets/da5935bc-e208-4b12-8005-e3a09c0c3c4b)
