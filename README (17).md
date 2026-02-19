# Data Transform SQL Project

## Database Creation

``` sql
CREATE DATABASE DATATRANSFORM;
USE DATATRANSFORM;
```

## Tables Structure

### Customers Table

  Column             Type           Description
  ------------------ -------------- ---------------------
  CustomerID         INT            Primary Key
  FirstName          VARCHAR(50)    Customer First Name
  LastName           VARCHAR(50)    Customer Last Name
  Email              VARCHAR(100)   Email Address
  RegistrationDate   DATE           Registration Date

``` sql
CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Email VARCHAR(100),
    RegistrationDate DATE
);
```

### Orders Table

  Column        Type      Description
  ------------- --------- --------------------
  OrderID       INT       Primary Key
  CustomerID    INT       Foreign Key
  OrderDate     DATE      Order Date
  TotalAmount   DECIMAL   Total Order Amount

``` sql
CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    TotalAmount DECIMAL(10,2),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);
```

### Employees Table

  Column       Type          Description
  ------------ ------------- --------------------
  EmployeeID   INT           Primary Key
  FirstName    VARCHAR(50)   Employee Name
  LastName     VARCHAR(50)   Employee Last Name
  Department   VARCHAR(50)   Department
  HireDate     DATE          Joining Date
  Salary       DECIMAL       Salary

``` sql
CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Department VARCHAR(50),
    HireDate DATE,
    Salary DECIMAL(10,2)
);
```

## Insert Queries

``` sql
CREATE DATABASE DATATRANSFORM;
USE DATATRANSFORM;

-- CREATE CUSTOME TABLE -- 

CREATE TABLE Customers (
    CustomerID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Email VARCHAR(100),
    RegistrationDate DATE
);

-- CREATE ORDERS TABLES -- 

CREATE TABLE Orders (
    OrderID INT PRIMARY KEY,
    CustomerID INT,
    OrderDate DATE,
    TotalAmount DECIMAL(10,2),
    FOREIGN KEY (CustomerID) REFERENCES Customers(CustomerID)
);

-- Create Employees Table --

CREATE TABLE Employees (
    EmployeeID INT PRIMARY KEY,
    FirstName VARCHAR(50),
    LastName VARCHAR(50),
    Department VARCHAR(50),
    HireDate DATE,
    Salary DECIMAL(10,2)
);

-- Insert Customers Data --
INSERT INTO Customers VALUES
(1, 'John', 'Doe', 'john.doe@email.com', '2022-03-15'),
(2, 'Jane', 'Smith', 'jane.smith@email.com', '2021-11-02'),
(3, 'Raj', 'Patel', 'raj.patel@email.com', '2022-06-10'),
(4, 'Amit', 'Sharma', 'amit.sharma@email.com', '2023-01-20'),
(5, 'Priya', 'Verma', 'priya.verma@email.com', '2021-09-25'),
(6, 'Neha', 'Singh', 'neha.singh@email.com', '2022-12-05'),
(7, 'Arjun', 'Mehta', 'arjun.mehta@email.com', '2023-03-18'),
(8, 'Karan', 'Joshi', 'karan.joshi@email.com', '2022-07-30'),
(9, 'Pooja', 'Desai', 'pooja.desai@email.com', '2023-05-11'),
(10, 'Rahul', 'Kumar', 'rahul.kumar@email.com', '2021-04-14');

-- Insert Orders Data --
INSERT INTO Orders VALUES
(101, 1, '2023-07-01', 150.50),
(102, 2, '2023-07-03', 200.75),
(103, 3, '2023-07-05', 500.00),
(104, 4, '2023-07-07', 1200.00),
(105, 5, '2023-07-10', 300.25),
(106, 6, '2023-07-12', 750.40),
(107, 7, '2023-07-15', 900.00),
(108, 8, '2023-07-18', 100.00),
(109, 9, '2023-07-20', 50.50),
(110, 10, '2023-07-22', 600.00);

-- Insert Employees Data --
INSERT INTO Employees VALUES
(1, 'Mark', 'Johnson', 'Sales', '2020-01-15', 50000),
(2, 'Susan', 'Lee', 'HR', '2021-03-20', 55000),
(3, 'Ankit', 'Patel', 'IT', '2019-08-10', 65000),
(4, 'Ravi', 'Kumar', 'Finance', '2022-02-25', 45000),
(5, 'Sneha', 'Shah', 'HR', '2021-12-01', 48000),
(6, 'Vikas', 'Singh', 'Sales', '2018-07-17', 70000),
(7, 'Nisha', 'Mehta', 'IT', '2020-09-09', 62000),
(8, 'Aarti', 'Joshi', 'Marketing', '2023-01-10', 40000),
(9, 'Manoj', 'Verma', 'Finance', '2017-05-05', 80000),
(10, 'Rohit', 'Desai', 'IT', '2022-06-30', 55000);

-- PROJECT QUERIES --

-- 1. INNER JOIN --

SELECT c.*, o.*
FROM Customers c
INNER JOIN Orders o ON c.CustomerID = o.CustomerID;

-- 2. LEFT JOIN --

SELECT c.*, o.*
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID;

-- 3. RIGHT JOIN --

SELECT c.*, o.*
FROM Customers c
RIGHT JOIN Orders o ON c.CustomerID = o.CustomerID;

-- 4. FULL OUTER JOIN --

SELECT c.*, o.*
FROM Customers c
LEFT JOIN Orders o ON c.CustomerID = o.CustomerID
UNION
SELECT c.*, o.*
FROM Customers c
RIGHT JOIN Orders o ON c.CustomerID = o.CustomerID;

-- 5. Customers with order > Average --

SELECT * FROM Customers
WHERE CustomerID IN (
    SELECT CustomerID FROM Orders
    WHERE TotalAmount > (SELECT AVG(TotalAmount) FROM Orders)
);

-- 6. Employees salary above average --

SELECT * FROM Employees
WHERE Salary > (SELECT AVG(Salary) FROM Employees);

-- 7. Extract Year and Month --

SELECT OrderID, YEAR(OrderDate) AS Year, MONTH(OrderDate) AS Month FROM Orders;

-- 8. Date Difference --

SELECT OrderID, DATEDIFF(CURDATE(), OrderDate) AS DaysDiff FROM Orders;

-- 9. Format Date --

SELECT OrderID, DATE_FORMAT(OrderDate, '%d-%b-%Y') AS FormattedDate FROM Orders;

-- 10. Full Name --

SELECT CONCAT(FirstName, ' ', LastName) AS FullName FROM Customers;

-- 11. Replace String --

SELECT REPLACE(FirstName, 'John', 'Jonathan') FROM Customers;

-- 12. Upper & Lower Case --

SELECT UPPER(FirstName), LOWER(LastName) FROM Customers;

-- 13. Trim Email --

SELECT TRIM(Email) FROM Customers;

-- 14. Running Total --

SELECT OrderID, TotalAmount,
SUM(TotalAmount) OVER (ORDER BY OrderDate) AS RunningTotal
FROM Orders;

-- 15. Rank Orders --

SELECT OrderID, TotalAmount,
RANK() OVER (ORDER BY TotalAmount DESC) AS RankOrder
FROM Orders;

-- 16. Discount CASE --

SELECT OrderID, TotalAmount,
CASE 
    WHEN TotalAmount > 1000 THEN TotalAmount * 0.90
    WHEN TotalAmount > 500 THEN TotalAmount * 0.95
    ELSE TotalAmount
END AS DiscountedPrice
FROM Orders;

-- 17. Employee Salary Category --

SELECT EmployeeID, FirstName, Salary,
CASE 
    WHEN Salary >= 70000 THEN 'High'
    WHEN Salary BETWEEN 50000 AND 69999 THEN 'Medium'
    ELSE 'Low'
END AS SalaryCategory
FROM Employees;
```

## Sample Select Queries

``` sql
SELECT * FROM Customers;
SELECT * FROM Orders;
SELECT * FROM Employees;
```

``` sql
SELECT c.FirstName, o.OrderID, o.TotalAmount
FROM Customers c
JOIN Orders o ON c.CustomerID = o.CustomerID;
```

------------------------------------------------------------------------

**Author:** Kripal K Prajapati\
**Project:** Data Transform SQL Assignment
