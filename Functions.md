-- Creating the modified university table
CREATE TABLE university (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    department VARCHAR(50),
    age INT,
    gpa DECIMAL(3, 2),
    graduation_year INT
);

-- Inserting data into university
INSERT INTO university (student_id, student_name, department, age, gpa, graduation_year) VALUES
    (1, 'Aditi', 'Physics', 21, 3.8, 2025),
    (2, 'Rohan', 'Mathematics', 20, 3.6, 2024),
    (3, 'Priya', 'Chemistry', 22, 3.7, 2025),
    (4, 'Naveen', 'Biology', 19, 3.9, 2026),
    (5, 'Karthik', 'Physics', 21, 3.5, 2025),
    (6, 'Lily', 'Computer Science', 22, 3.9, 2023),
    (7, 'Zara', 'Biology', 20, 3.4, 2024);

-- Query to display all records from university
SELECT * FROM university;
![Screenshot_20241104-203809_Chrome](https://github.com/user-attachments/assets/553fd014-0bb1-4dc4-a5b1-2c495214776b)
SELECT COUNT(*) AS total_students FROM university;
![Screenshot_20241104-204036_Chrome](https://github.com/user-attachments/assets/d508deb7-0163-425b-8a42-06d0846be654)

SELECT SUM(gpa) AS total_gpa FROM university;
![Screenshot_20241104-204256_Chrome](https://github.com/user-attachments/assets/6622786c-0cec-4869-b839-bc0db6c32fd9)

SELECT MAX(gpa) AS max_gpa FROM university;
SELECT MIN(gpa) AS min_gpa FROM university;
![Screenshot_20241104-204506_Chrome](https://github.com/user-attachments/assets/ee289f9f-dedf-4fdd-a68d-0a47b9af2c5c)

SELECT student_id, UPPER(student_name) AS student_name_upper, department, age, gpa, graduation_year 
FROM university;
![Screenshot_20241104-204359_Chrome](https://github.com/user-attachments/assets/34f58853-428e-4c49-acba-c2cef4dfedbf)

SELECT student_id, CONCAT(student_name, ' - ', department) AS student_department, age, gpa, graduation_year 
FROM university;
