-- Creating the modified Users table
CREATE TABLE Users (
    user_id INT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    account_status VARCHAR(10) CHECK (account_status IN ('active', 'inactive', 'suspended')),
    last_login DATE
);

INSERT INTO Users (user_id, first_name, last_name, account_status, last_login) VALUES
    (1, 'Aditi', 'Sharma', 'active', '2024-10-10'),
    (2, 'Rohan', 'Patel', 'inactive', '2024-09-25'),
    (3, 'Priya', 'Verma', 'active', '2024-10-12'),
    (4, 'Aman', 'Singh', 'suspended', '2024-08-15'),
    (5, 'Sara', 'Khan', 'active', '2024-10-14');
SELECT * FROM Users;
CREATE VIEW ActiveUsers AS 
SELECT user_id, first_name, last_name, last_login 
FROM Users 
WHERE account_status = 'active';

SELECT * FROM ActiveUsers;
![Screenshot_20241104-205904_Chrome](https://github.com/user-attachments/assets/b80b04ed-46a9-4a31-be62-7602598d5eda)
