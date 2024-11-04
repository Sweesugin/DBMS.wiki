-- Creating the modified Customer table
CREATE TABLE Customer (
    customer_id INT PRIMARY KEY,
    customer_name VARCHAR(50) NOT NULL,
    location VARCHAR(50),
    customer_email VARCHAR(100)
);

-- Creating the modified Purchases table
CREATE TABLE Purchases (
    purchase_id INT PRIMARY KEY,
    customer_id INT,
    total DECIMAL(10, 2),
    purchase_date DATE,
    FOREIGN KEY (customer_id) REFERENCES Customer(customer_id)
);

-- Inserting new data into Customer
INSERT INTO Customer (customer_id, customer_name, location, customer_email) VALUES
    (1, 'Amit', 'New York', 'amit@example.com'),
    (2, 'Leena', 'Mumbai', 'leena@example.com'),
    (3, 'Carlos', 'Madrid', 'carlos@example.com'),
    (4, 'Sara', 'London', 'sara@example.com'),
    (5, 'John', 'Tokyo', 'john@example.com');

-- Inserting new data into Purchases
INSERT INTO Purchases (purchase_id, customer_id, total, purchase_date) VALUES
    (1, 1, 1200.00, '2024-10-01'),
    (2, 1, 800.00, '2024-10-05'),
    (3, 2, 450.00, '2024-10-02'),
    (4, 3, 900.00, '2024-10-04'),
    (5, 5, 300.00, '2024-10-03');
Select*FROM customer;
![Screenshot_20241104-205133_Chrome](https://github.com/user-attachments/assets/3f72655b-9fe3-429b-9e19-4cfdd60148f8)
