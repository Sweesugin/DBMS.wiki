-- Creating the modified department table
CREATE TABLE department (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL,
    established_date DATE,
    location VARCHAR(50),
    head_of_department VARCHAR(50)
);

-- Creating the modified employee table with additional column for salary
CREATE TABLE employee (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(30) NOT NULL,
    role VARCHAR(20) DEFAULT 'Trainee',
    salary DECIMAL(10, 2),
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES department(dept_id)
);

-- Inserting new data into department
INSERT INTO department (dept_id, dept_name, established_date, location, head_of_department) VALUES
    (1, 'Research and Development', '2020-03-01', 'New York', 'Dr. Smith'),
    (2, 'Human Resources', '2021-07-15', 'Los Angeles', 'Mr. Johnson'),
    (3, 'Marketing', '2019-05-20', 'Chicago', 'Ms. Davis');

-- Inserting new data into employee
INSERT INTO employee (emp_id, emp_name, role, salary, dept_id) VALUES
    (1, 'Alice', 'Researcher', 70000.00, 1),
    (2, 'Bob', 'HR Manager', 65000.00, 2),
    (3, 'Charlie', 'Analyst', 55000.00, 1),
    (4, 'Dana', 'Marketing Specialist', 60000.00, 3),


SELECT * FROM department;

SELECT * FROM employee;
  
![Screenshot_20241104-202944_Chrome](https://github.com/user-attachments/assets/c569f6c9-852d-4776-b290-6fbf57e34810)