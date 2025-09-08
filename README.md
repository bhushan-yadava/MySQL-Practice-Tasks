# 🚀 MySQL Practice Tasks – Database Creation, JOIN Operations, Backup & Restore

This project demonstrates hands-on practice with **MySQL** to develop database management skills. It covers:

1. Creating a database, tables, and inserting records.  
2. Writing SQL queries to retrieve and update data.  
3. Setting up a foreign key relationship and using JOIN operations.  
4. Performing full database backup and restoring from backup.

---

## ✅ Task 1 – Create Database, Table, Insert Records & Basic Queries

### ➤ Create Database and Table

```sql
CREATE DATABASE company;
USE company;

CREATE TABLE employees (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    department VARCHAR(50),
    salary DECIMAL(10,2)
);

INSERT INTO employees (name, department, salary) VALUES
('Alice Johnson', 'HR', 50000.00),
('Bob Smith', 'Engineering', 70000.00),
('Carol Davis', 'Finance', 65000.00),
('David Brown', 'Engineering', 72000.00),
('Eve Wilson', 'Marketing', 55000.00);


