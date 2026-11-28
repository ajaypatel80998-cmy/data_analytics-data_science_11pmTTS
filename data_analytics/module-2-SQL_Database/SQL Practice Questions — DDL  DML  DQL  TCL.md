# SQL Practice Questions — DDL | DML | DQL | TCL

 ## Intermediate Level — 1–50

 ### DDL

 1. What is the difference between `CREATE`, `ALTER`, `DROP`, and `TRUNCATE` in SQL?
2. How do you create a table named `employees` with columns `employee_id`, `name`, `salary`, and `department_id`?
3. How do you add a new column `email` to an existing `employees` table?
4. How do you modify the data type of the `salary` column?
5. How do you rename a column in an existing table?
6. How do you rename the `employees` table to `staff`?
7. How do you remove the `email` column from the `employees` table?
8. How do you create a table with a primary key?
9. How do you create a table with a `NOT NULL` constraint?
10. How do you create a table with a `UNIQUE` constraint?
11. How do you create a table with a `DEFAULT` constraint?
12. How do you create a table with a `CHECK` constraint ensuring salary is greater than `0`?
13. How do you create a foreign key between `employees` and `departments`?
14. What happens to the table structure and data when `TRUNCATE` is executed?
15. What is the difference between `DROP TABLE` and `TRUNCATE TABLE`?

 ### DML

 16. How do you insert a single employee record into the `employees` table?
17. How do you insert multiple employee records using a single `INSERT` statement?
18. How do you update the salary of a specific employee?
19. How do you increase the salary of all employees by 10%?
20. How do you update employees belonging to a specific department?
21. How do you delete a specific employee using `DELETE`?
22. How do you delete all employees belonging to a specific department?
23. What is the difference between `DELETE` and `TRUNCATE`?
24. How can you copy data from one table into another using `INSERT INTO ... SELECT`?
25. How do you update multiple columns of a record in a single `UPDATE` statement?
26. How do you delete employees whose salary is below a specific amount?
27. How do you insert a record while explicitly specifying only selected columns?
28. How do you insert records from a `SELECT` query into another table?
29. What happens if an `UPDATE` statement is executed without a `WHERE` clause?
30. What happens if a `DELETE` statement is executed without a `WHERE` clause?

 ### DQL

 31. How do you retrieve all records from the `employees` table?
32. How do you retrieve only the `name` and `salary` columns from `employees`?
33. How do you retrieve employees whose salary is greater than `50,000`?
34. How do you retrieve employees belonging to either the IT or HR department?
35. How do you sort employees by salary in descending order?
36. How do you retrieve unique department IDs from the `employees` table?
37. How do you find employees whose names start with the letter `A`?
38. How do you find employees whose names contain the word `an`?
39. How do you retrieve employees whose salary falls between `40,000` and `80,000`?
40. How do you retrieve employees whose department ID is `NULL`?
41. How do you calculate the average salary of all employees?
42. How do you find the maximum and minimum salary from the `employees` table?
43. How do you count the total number of employees?
44. How do you count employees in each department?
45. How do you find departments having more than five employees?
46. How do you retrieve the top five highest-paid employees?
47. How do you join `employees` with `departments` to display employee names and department names?
48. What is the difference between `WHERE` and `HAVING`?
49. How do you find employees who do not have a matching department?
50. How do you retrieve employees sorted first by department and then by salary?

 ### TCL

 51. What is the purpose of `COMMIT` in SQL?
52. What is the purpose of `ROLLBACK` in SQL?
53. What is a `SAVEPOINT`?
54. How do you create a savepoint named `sp1`?
55. How do you rollback a transaction to a specific savepoint?
56. What happens to uncommitted changes when a `ROLLBACK` is executed?
57. What happens to savepoints after a `COMMIT`?
58. How does transaction control differ from data manipulation?
59. Can a transaction contain multiple `INSERT`, `UPDATE`, and `DELETE` statements?
60. Why is transaction control important when modifying critical business data?

---

 # Advanced Level — 61–100

 ### DDL

 61. How would you design a normalized database schema for `customers`, `orders`, `products`, and `order_items`?
62. How would you create a composite primary key for an `order_items` table?
63. How would you create multiple foreign keys in a single table?
64. How would you define a foreign key with `ON DELETE CASCADE`?
65. How would you define a foreign key with `ON DELETE SET NULL`?
66. What problems can occur when altering a table that contains millions of rows?
67. How would you add a `NOT NULL` constraint to an existing column that already contains `NULL` values?
68. How would you add a `UNIQUE` constraint to an existing column containing duplicate values?
69. What is the difference between a primary key, unique key, and foreign key?
70. How would you design constraints to prevent duplicate order records?
71. How would you create a table containing generated or identity columns?
72. What is the difference between a clustered and non-clustered index?
73. How would you create an index on multiple columns?
74. When would you create a composite index instead of multiple single-column indexes?
75. How can database schema changes affect existing applications and queries?

 ### DML

 76. How would you update employee salaries based on the average salary of their department?
77. How would you update records in one table using data from another table?
78. How would you delete duplicate records while keeping only one record from each duplicate group?
79. How would you delete customers who have never placed an order?
80. How would you insert only new customers from a staging table into the main customer table?
81. How would you synchronize records between a source table and a target table?
82. How would you perform an upsert operation when a record already exists?
83. How would you update multiple rows with different values in a single statement?
84. How would you increase salaries by different percentages based on employee departments?
85. How would you move data from an active table to an archive table and then remove it from the active table?
86. How would you safely delete millions of records without causing a long-running transaction?
87. What issues can occur when multiple users update the same row simultaneously?
88. How can foreign key constraints affect `DELETE` and `UPDATE` operations?
89. How would you use a staging table to validate data before inserting it into a production table?
90. How would you handle an `INSERT` operation when some source records violate a unique constraint?

 ### DQL

 91. How would you find the second-highest salary without using `LIMIT` or `TOP`?
92. How would you find the third-highest salary using a window function?
93. How would you find the highest-paid employee in each department?
94. How would you find employees whose salary is greater than their department's average salary?
95. How would you find duplicate records based on multiple columns?
96. How would you find customers who placed orders in every month of a given year?
97. How would you find the top three highest-selling products in each category?
98. How would you calculate a running total of sales ordered by transaction date?
99. How would you find consecutive days on which a customer placed orders?
100. How would you write a query to identify employees whose salary increased compared with their previous salary record?



**ans**

# SQL Questions 1–100 — Answers

## Intermediate Level

# DDL

### 1. What is the difference between `CREATE`, `ALTER`, `DROP`, and `TRUNCATE` in SQL?

| Command    | Purpose                                           |
| ---------- | ------------------------------------------------- |
| `CREATE`   | New database/table/object બનાવે છે                |
| `ALTER`    | Existing tableનું structure બદલવા માટે            |
| `DROP`     | Table/database/object સંપૂર્ણપણે delete કરવા માટે |
| `TRUNCATE` | Tableનો બધો data delete કરે છે, structure રાખે છે |

Examples:

```sql
CREATE TABLE employees (
    employee_id INT,
    name VARCHAR(100)
);
```

```sql
ALTER TABLE employees
ADD email VARCHAR(150);
```

```sql
DROP TABLE employees;
```

```sql
TRUNCATE TABLE employees;
```

---

### 2. How do you create a table named `employees`?

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2),
    department_id INT
);
```

---

### 3. How do you add a new column `email`?

```sql
ALTER TABLE employees
ADD email VARCHAR(150);
```

---

### 4. How do you modify the data type of the `salary` column?

```sql
ALTER TABLE employees
MODIFY salary DECIMAL(12,2);
```

---

### 5. How do you rename a column?

```sql
ALTER TABLE employees
RENAME COLUMN name TO employee_name;
```

---

### 6. How do you rename the `employees` table to `staff`?

```sql
RENAME TABLE employees TO staff;
```

---

### 7. How do you remove the `email` column?

```sql
ALTER TABLE employees
DROP COLUMN email;
```

---

### 8. How do you create a table with a primary key?

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2)
);
```

---

### 9. How do you create a table with a `NOT NULL` constraint?

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2)
);
```

---

### 10. How do you create a table with a `UNIQUE` constraint?

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150) UNIQUE
);
```

---

### 11. How do you create a table with a `DEFAULT` constraint?

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2) DEFAULT 30000
);
```

જો salary insert કરતી વખતે ન આપો તો default value `30000` આવશે.

---

### 12. How do you create a table with a `CHECK` constraint?

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2),
    CHECK (salary > 0)
);
```

Salary `0` અથવા negative નહીં હોઈ શકે.

---

### 13. How do you create a foreign key between `employees` and `departments`?

```sql
CREATE TABLE departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);
```

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10,2),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
);
```

---

### 14. What happens when `TRUNCATE` is executed?

```sql
TRUNCATE TABLE employees;
```

* બધા rows delete થાય છે.
* Table structure રહે છે.
* Columns અને constraints રહે છે.
* Table empty થઈ જાય છે.
* MySQLમાં `AUTO_INCREMENT` સામાન્ય રીતે reset થાય છે.

---

### 15. Difference between `DROP TABLE` and `TRUNCATE TABLE`

| `DROP TABLE`                 | `TRUNCATE TABLE`         |
| ---------------------------- | ------------------------ |
| Data delete થાય              | Data delete થાય          |
| Structure પણ delete થાય      | Structure રહે            |
| Table અસ્તિત્વમાં રહેતી નથી  | Empty table રહે          |
| ફરી `CREATE TABLE` કરવું પડે | ફરી data insert કરી શકાય |

---

# DML

### 16. How do you insert a single employee record?

```sql
INSERT INTO employees (employee_id, name, salary, department_id)
VALUES (1, 'Ajay', 50000, 1);
```

---

### 17. How do you insert multiple employee records?

```sql
INSERT INTO employees
(employee_id, name, salary, department_id)
VALUES
(1, 'Ajay', 50000, 1),
(2, 'Rahul', 60000, 2),
(3, 'Amit', 55000, 1);
```

---

### 18. How do you update the salary of a specific employee?

```sql
UPDATE employees
SET salary = 60000
WHERE employee_id = 1;
```

---

### 19. How do you increase salary of all employees by 10%?

```sql
UPDATE employees
SET salary = salary * 1.10;
```

---

### 20. How do you update employees belonging to a specific department?

```sql
UPDATE employees
SET salary = salary + 5000
WHERE department_id = 2;
```

---

### 21. How do you delete a specific employee?

```sql
DELETE FROM employees
WHERE employee_id = 5;
```

---

### 22. How do you delete all employees belonging to a specific department?

```sql
DELETE FROM employees
WHERE department_id = 3;
```

---

### 23. Difference between `DELETE` and `TRUNCATE`

| `DELETE`                      | `TRUNCATE`                   |
| ----------------------------- | ---------------------------- |
| Specific rows delete કરી શકાય | બધા rows delete થાય          |
| `WHERE` વાપરી શકાય            | `WHERE` વાપરી શકાતું નથી     |
| DML command                   | DDL-style operation          |
| Selected data delete કરી શકાય | Entire table data delete થાય |

---

### 24. How do you copy data using `INSERT INTO ... SELECT`?

```sql
INSERT INTO employee_backup
(employee_id, name, salary)
SELECT employee_id, name, salary
FROM employees;
```

---

### 25. How do you update multiple columns?

```sql
UPDATE employees
SET name = 'Ajay Patel',
    salary = 70000,
    department_id = 2
WHERE employee_id = 1;
```

---

### 26. How do you delete employees whose salary is below a specific amount?

```sql
DELETE FROM employees
WHERE salary < 30000;
```

---

### 27. How do you insert a record with selected columns?

```sql
INSERT INTO employees (name, salary)
VALUES ('Mansi', 45000);
```

---

### 28. How do you insert records from a `SELECT` query?

```sql
INSERT INTO employee_backup
(employee_id, name, salary)
SELECT employee_id, name, salary
FROM employees
WHERE salary > 50000;
```

---

### 29. What happens if `UPDATE` is executed without `WHERE`?

```sql
UPDATE employees
SET salary = 50000;
```

**All employeesની salary `50000` થઈ જશે.**

---

### 30. What happens if `DELETE` is executed without `WHERE`?

```sql
DELETE FROM employees;
```

**Employees tableના બધા records delete થઈ જશે.**

---

# DQL

### 31. How do you retrieve all records?

```sql
SELECT *
FROM employees;
```

---

### 32. How do you retrieve only `name` and `salary`?

```sql
SELECT name, salary
FROM employees;
```

---

### 33. How do you retrieve employees whose salary is greater than `50,000`?

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

---

### 34. How do you retrieve employees from IT or HR?

```sql
SELECT *
FROM employees
WHERE department_id IN (
    SELECT department_id
    FROM departments
    WHERE department_name IN ('IT', 'HR')
);
```

---

### 35. How do you sort employees by salary descending?

```sql
SELECT *
FROM employees
ORDER BY salary DESC;
```

---

### 36. How do you retrieve unique department IDs?

```sql
SELECT DISTINCT department_id
FROM employees;
```

---

### 37. How do you find employees whose names start with `A`?

```sql
SELECT *
FROM employees
WHERE name LIKE 'A%';
```

---

### 38. How do you find employees whose names contain `an`?

```sql
SELECT *
FROM employees
WHERE name LIKE '%an%';
```

---

### 39. How do you retrieve salary between `40,000` and `80,000`?

```sql
SELECT *
FROM employees
WHERE salary BETWEEN 40000 AND 80000;
```

`BETWEEN` બંને values include કરે છે.

---

### 40. How do you retrieve employees whose department ID is `NULL`?

```sql
SELECT *
FROM employees
WHERE department_id IS NULL;
```

---

### 41. How do you calculate average salary?

```sql
SELECT AVG(salary) AS average_salary
FROM employees;
```

---

### 42. How do you find maximum and minimum salary?

```sql
SELECT
    MAX(salary) AS maximum_salary,
    MIN(salary) AS minimum_salary
FROM employees;
```

---

### 43. How do you count total employees?

```sql
SELECT COUNT(*) AS total_employees
FROM employees;
```

---

### 44. How do you count employees in each department?

```sql
SELECT department_id, COUNT(*) AS employee_count
FROM employees
GROUP BY department_id;
```

---

### 45. How do you find departments having more than five employees?

```sql
SELECT department_id, COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```

---

### 46. How do you retrieve top five highest-paid employees?

```sql
SELECT *
FROM employees
ORDER BY salary DESC
LIMIT 5;
```

---

### 47. How do you join employees with departments?

```sql
SELECT
    e.name AS employee_name,
    d.department_name
FROM employees e
JOIN departments d
    ON e.department_id = d.department_id;
```

---

### 48. Difference between `WHERE` and `HAVING`

* `WHERE` → rowsને filter કરે છે.
* `HAVING` → grouped resultsને filter કરે છે.

Example:

```sql
SELECT department_id, COUNT(*) AS total
FROM employees
WHERE salary > 30000
GROUP BY department_id
HAVING COUNT(*) > 5;
```

---

### 49. How do you find employees without a matching department?

```sql
SELECT e.*
FROM employees e
LEFT JOIN departments d
    ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

---

### 50. How do you sort first by department and then salary?

```sql
SELECT *
FROM employees
ORDER BY department_id ASC, salary DESC;
```

---

# TCL

### 51. What is the purpose of `COMMIT`?

`COMMIT` transactionના changes permanently save કરે છે.

```sql
COMMIT;
```

---

### 52. What is the purpose of `ROLLBACK`?

`ROLLBACK` uncommitted changesને undo કરે છે.

```sql
ROLLBACK;
```

---

### 53. What is a `SAVEPOINT`?

`SAVEPOINT` transactionની અંદર એક temporary point બનાવે છે, જ્યાંથી પછી rollback કરી શકાય.

---

### 54. How do you create a savepoint named `sp1`?

```sql
SAVEPOINT sp1;
```

---

### 55. How do you rollback to a savepoint?

```sql
ROLLBACK TO SAVEPOINT sp1;
```

---

### 56. What happens to uncommitted changes after `ROLLBACK`?

Uncommitted `INSERT`, `UPDATE`, અને `DELETE` changes undo થઈ જાય છે.

---

### 57. What happens to savepoints after `COMMIT`?

`COMMIT` પછી current transactionના savepoints release થઈ જાય છે.

---

### 58. How does transaction control differ from data manipulation?

**DML:**

```text
INSERT
UPDATE
DELETE
```

**TCL:**

```text
COMMIT
ROLLBACK
SAVEPOINT
```

DML dataમાં changes કરે છે, જ્યારે TCL transactionને control કરે છે.

---

### 59. Can a transaction contain multiple `INSERT`, `UPDATE`, and `DELETE` statements?

Yes.

```sql
START TRANSACTION;

INSERT INTO employees (name, salary)
VALUES ('Ajay', 50000);

UPDATE employees
SET salary = salary + 5000
WHERE employee_id = 1;

DELETE FROM employees
WHERE employee_id = 10;

COMMIT;
```

---

### 60. Why is transaction control important?

Transaction control:

* Data consistency જાળવે છે.
* Mistake થાય તો `ROLLBACK` કરી શકાય.
* Multiple operationsને એક transactionમાં રાખી શકાય.
* Critical business dataને safely modify કરી શકાય.

---

# Advanced Level

# DDL

### 61. How would you design a normalized database schema?

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE
);

CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) NOT NULL
);

CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
);

CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT NOT NULL,
    price DECIMAL(10,2) NOT NULL,

    PRIMARY KEY (order_id, product_id),

    FOREIGN KEY (order_id)
        REFERENCES orders(order_id),

    FOREIGN KEY (product_id)
        REFERENCES products(product_id)
);
```

Relationship:

```text
customers
    |
    | 1-to-many
    ↓
orders
    |
    | 1-to-many
    ↓
order_items
    ↑
    |
products
```

---

### 62. How do you create a composite primary key?

```sql
CREATE TABLE order_items (
    order_id INT,
    product_id INT,
    quantity INT,

    PRIMARY KEY (order_id, product_id)
);
```

---

### 63. How do you create multiple foreign keys?

```sql
CREATE TABLE order_items (
    order_id INT,
    product_id INT,

    FOREIGN KEY (order_id)
        REFERENCES orders(order_id),

    FOREIGN KEY (product_id)
        REFERENCES products(product_id)
);
```

---

### 64. How do you define `ON DELETE CASCADE`?

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,

    FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
        ON DELETE CASCADE
);
```

Parent record delete થાય ત્યારે related child records પણ delete થઈ શકે છે.

---

### 65. How do you define `ON DELETE SET NULL`?

```sql
CREATE TABLE employees (
    employee_id INT PRIMARY KEY,
    department_id INT NULL,

    FOREIGN KEY (department_id)
        REFERENCES departments(department_id)
        ON DELETE SET NULL
);
```

Department delete થાય ત્યારે `department_id` `NULL` થઈ જશે.

---

### 66. What problems can occur when altering a table with millions of rows?

* ALTER લાંબો સમય લઈ શકે.
* Table lock થઈ શકે.
* Application slow થઈ શકે.
* Disk space વધારે લાગી શકે.
* Database performance પર અસર થઈ શકે.

---

### 67. How do you add `NOT NULL` when NULL values already exist?

First NULL values fix કરો:

```sql
UPDATE employees
SET name = 'Unknown'
WHERE name IS NULL;
```

Then:

```sql
ALTER TABLE employees
MODIFY name VARCHAR(100) NOT NULL;
```

---

### 68. How do you add `UNIQUE` when duplicate values exist?

First duplicates શોધો:

```sql
SELECT email, COUNT(*)
FROM employees
GROUP BY email
HAVING COUNT(*) > 1;
```

Duplicates fix કર્યા પછી:

```sql
ALTER TABLE employees
ADD CONSTRAINT uq_employee_email UNIQUE (email);
```

---

### 69. Difference between Primary Key, Unique Key and Foreign Key

| Key         | Purpose                            |
| ----------- | ---------------------------------- |
| Primary Key | Rowને uniquely identify કરે        |
| Unique Key  | Duplicate values રોકે              |
| Foreign Key | બે tables વચ્ચે relationship બનાવે |

---

### 70. How would you prevent duplicate order records?

Example:

```sql
ALTER TABLE orders
ADD CONSTRAINT uq_customer_order_date
UNIQUE (customer_id, order_date);
```

Actual business rule પ્રમાણે unique columns પસંદ કરવા જોઈએ.

---

### 71. How do you create generated or identity columns?

MySQLમાં identity-style column:

```sql
CREATE TABLE employees (
    employee_id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);
```

Generated column:

```sql
CREATE TABLE products (
    price DECIMAL(10,2),
    quantity INT,

    total DECIMAL(12,2)
        GENERATED ALWAYS AS (price * quantity) STORED
);
```

---

### 72. Difference between clustered and non-clustered index

* **Clustered index:** table data index key પ્રમાણે organized હોય છે.
* **Non-clustered index:** અલગ index structure હોય છે જે table rows તરફ reference કરે છે.

MySQL InnoDBમાં Primary Key clustered index તરીકે કામ કરે છે.

---

### 73. How do you create an index on multiple columns?

```sql
CREATE INDEX idx_dept_salary
ON employees (department_id, salary);
```

---

### 74. When would you use a composite index?

જ્યારે queryમાં multiple columns સાથે વારંવાર search/filter થાય.

Example:

```sql
SELECT *
FROM employees
WHERE department_id = 2
AND salary > 50000;
```

Index:

```sql
CREATE INDEX idx_dept_salary
ON employees (department_id, salary);
```

---

### 75. How can schema changes affect applications?

Schema changes:

* Existing queries break કરી શકે.
* Applicationsમાં errors આવી શકે.
* Existing inserts fail થઈ શકે.
* Performance બદલાઈ શકે.
* Data type conflicts થઈ શકે.

---

# DML

### 76. How would you update employee salaries based on department average?

```sql
UPDATE employees e
JOIN (
    SELECT department_id, AVG(salary) AS avg_salary
    FROM employees
    GROUP BY department_id
) a
ON e.department_id = a.department_id
SET e.salary = a.avg_salary
WHERE e.salary < a.avg_salary;
```

---

### 77. How would you update one table using another table?

```sql
UPDATE employees e
JOIN departments d
    ON e.department_id = d.department_id
SET e.department_name = d.department_name;
```

---

### 78. How would you delete duplicate records while keeping one?

Example: duplicate email હોય:

```sql
DELETE e1
FROM employees e1
JOIN employees e2
    ON e1.email = e2.email
   AND e1.employee_id > e2.employee_id;
```

આ smallest `employee_id` રાખે છે.

---

### 79. How would you delete customers who never placed an order?

```sql
DELETE c
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
```

---

### 80. How would you insert only new customers from staging table?

```sql
INSERT INTO customers
(customer_id, customer_name, email)
SELECT
    s.customer_id,
    s.customer_name,
    s.email
FROM staging_customers s
LEFT JOIN customers c
    ON c.customer_id = s.customer_id
WHERE c.customer_id IS NULL;
```

---

### 81. How would you synchronize source and target tables?

```sql
INSERT INTO employees
(employee_id, name, salary)
SELECT employee_id, name, salary
FROM staging_employees
ON DUPLICATE KEY UPDATE
    name = VALUES(name),
    salary = VALUES(salary);
```

---

### 82. How would you perform an upsert?

MySQL:

```sql
INSERT INTO employees
(employee_id, name, salary)
VALUES (1, 'Ajay', 60000)
ON DUPLICATE KEY UPDATE
    name = VALUES(name),
    salary = VALUES(salary);
```

Record ન હોય → `INSERT`

Record હોય → `UPDATE`

---

### 83. How would you update multiple rows with different values?

```sql
UPDATE employees
SET salary = CASE employee_id
    WHEN 1 THEN 60000
    WHEN 2 THEN 70000
    WHEN 3 THEN 65000
END
WHERE employee_id IN (1, 2, 3);
```

---

### 84. How would you increase salaries by different percentages?

```sql
UPDATE employees
SET salary = CASE
    WHEN department_id = 1 THEN salary * 1.10
    WHEN department_id = 2 THEN salary * 1.15
    WHEN department_id = 3 THEN salary * 1.20
    ELSE salary
END;
```

---

### 85. How would you move data from active table to archive table?

```sql
START TRANSACTION;

INSERT INTO employees_archive
SELECT *
FROM employees
WHERE employee_id = 100;

DELETE FROM employees
WHERE employee_id = 100;

COMMIT;
```

---

### 86. How would you safely delete millions of records?

Batch deletionનો ઉપયોગ કરો:

```sql
DELETE FROM employees
WHERE salary < 20000
LIMIT 10000;
```

આને repeatedly small batchesમાં execute કરી શકાય.

---

### 87. What issues can occur when multiple users update the same row?

Possible problems:

* Lost updates
* Lock waits
* Deadlocks
* Blocking
* Inconsistent data

---

### 88. How can foreign keys affect `DELETE` and `UPDATE`?

Foreign key parent અને child records વચ્ચે relationship રાખે છે.

Possible actions:

```sql
ON DELETE CASCADE
ON DELETE SET NULL
ON DELETE RESTRICT
```

Foreign keyના કારણે parent record delete/update prevent પણ થઈ શકે છે.

---

### 89. How would you use a staging table to validate data?

Invalid data શોધો:

```sql
SELECT *
FROM staging_customers
WHERE customer_name IS NULL
   OR email IS NULL;
```

Valid records insert કરો:

```sql
INSERT INTO customers
(customer_id, customer_name, email)
SELECT
    customer_id,
    customer_name,
    email
FROM staging_customers
WHERE customer_name IS NOT NULL
  AND email IS NOT NULL;
```

---

### 90. How would you handle unique constraint violations?

Duplicates ignore કરવા:

```sql
INSERT IGNORE INTO customers
(email, customer_name)
SELECT email, customer_name
FROM staging_customers;
```

અથવા duplicate હોય ત્યારે update:

```sql
INSERT INTO customers
(email, customer_name)
SELECT email, customer_name
FROM staging_customers
ON DUPLICATE KEY UPDATE
    customer_name = VALUES(customer_name);
```

---

# DQL

### 91. How would you find the second-highest salary without `LIMIT` or `TOP`?

```sql
SELECT MAX(salary) AS second_highest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

---

### 92. How would you find the third-highest salary using a window function?

```sql
SELECT *
FROM (
    SELECT
        e.*,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM employees e
) x
WHERE salary_rank = 3;
```

---

### 93. How would you find the highest-paid employee in each department?

```sql
SELECT *
FROM (
    SELECT
        e.*,
        DENSE_RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS rnk
    FROM employees e
) x
WHERE rnk = 1;
```

---

### 94. How would you find employees whose salary is greater than department average?

```sql
SELECT *
FROM (
    SELECT
        e.*,
        AVG(salary) OVER (
            PARTITION BY department_id
        ) AS department_avg
    FROM employees e
) x
WHERE salary > department_avg;
```

---

### 95. How would you find duplicate records based on multiple columns?

Example: same name and email:

```sql
SELECT
    name,
    email,
    COUNT(*) AS duplicate_count
FROM employees
GROUP BY name, email
HAVING COUNT(*) > 1;
```

---

### 96. How would you find customers who placed orders every month of a given year?

Example: 2026:

```sql
SELECT customer_id
FROM orders
WHERE YEAR(order_date) = 2026
GROUP BY customer_id
HAVING COUNT(DISTINCT MONTH(order_date)) = 12;
```

---

### 97. How would you find the top three highest-selling products in each category?

```sql
WITH product_sales AS (
    SELECT
        p.category_id,
        p.product_id,
        p.product_name,
        SUM(oi.quantity) AS total_sold
    FROM products p
    JOIN order_items oi
        ON p.product_id = oi.product_id
    GROUP BY
        p.category_id,
        p.product_id,
        p.product_name
),
ranked AS (
    SELECT
        product_sales.*,
        DENSE_RANK() OVER (
            PARTITION BY category_id
            ORDER BY total_sold DESC
        ) AS rnk
    FROM product_sales
)
SELECT *
FROM ranked
WHERE rnk <= 3;
```

---

### 98. How would you calculate a running total of sales?

```sql
SELECT
    transaction_date,
    amount,
    SUM(amount) OVER (
        ORDER BY transaction_date
    ) AS running_total
FROM sales
ORDER BY transaction_date;
```

---

### 99. How would you find consecutive days on which a customer placed orders?

```sql
WITH order_days AS (
    SELECT DISTINCT
        customer_id,
        DATE(order_date) AS order_day
    FROM orders
),
numbered AS (
    SELECT
        customer_id,
        order_day,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_day
        ) AS rn
    FROM order_days
),
groups_data AS (
    SELECT
        customer_id,
        order_day,
        DATE_SUB(order_day, INTERVAL rn DAY) AS grp
    FROM numbered
)
SELECT
    customer_id,
    MIN(order_day) AS start_day,
    MAX(order_day) AS end_day,
    COUNT(*) AS consecutive_days
FROM groups_data
GROUP BY customer_id, grp
HAVING COUNT(*) >= 2;
```

---

### 100. How would you identify employees whose salary increased compared with their previous salary?

Assume table:

```text
employee_salary_history
(employee_id, salary, changed_at)
```

Query:

```sql
WITH salary_history AS (
    SELECT
        employee_id,
        salary,
        changed_at,
        LAG(salary) OVER (
            PARTITION BY employee_id
            ORDER BY changed_at
        ) AS previous_salary
    FROM employee_salary_history
)
SELECT *
FROM salary_history
WHERE previous_salary IS NOT NULL
  AND salary > previous_salary;
```

`LAG()` previous salary આપે છે, પછી current salary સાથે comparison થાય છે.

---

# Quick SQL Revision

| Category         | Commands                                                               |
| ---------------- | ---------------------------------------------------------------------- |
| DDL              | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`                                  |
| DML              | `INSERT`, `UPDATE`, `DELETE`                                           |
| DQL              | `SELECT`                                                               |
| TCL              | `COMMIT`, `ROLLBACK`, `SAVEPOINT`                                      |
| Constraints      | `PRIMARY KEY`, `FOREIGN KEY`, `UNIQUE`, `NOT NULL`, `CHECK`, `DEFAULT` |
| Filtering        | `WHERE`, `IN`, `BETWEEN`, `LIKE`, `IS NULL`                            |
| Grouping         | `GROUP BY`, `HAVING`                                                   |
| Sorting          | `ORDER BY`                                                             |
| Aggregate        | `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`                                    |
| Joins            | `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`                                |
| Window Functions | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `SUM() OVER`                |
| CTE              | `WITH`                                                                 |
| Upsert           | `ON DUPLICATE KEY UPDATE`                                              |

# Important Beginner Notes

### `DELETE`

```sql
DELETE FROM employees
WHERE employee_id = 1;
```

Specific rows delete કરી શકાય.

### `TRUNCATE`

```sql
TRUNCATE TABLE employees;
```

Tableનો બધો data delete થાય છે, પરંતુ structure રહે છે.

### `DROP`

```sql
DROP TABLE employees;
```

Table અને structure બંને delete થાય છે.

### `WHERE`

Rows filter કરવા માટે:

```sql
SELECT *
FROM employees
WHERE salary > 50000;
```

### `HAVING`

Groups filter કરવા માટે:

```sql
SELECT department_id, COUNT(*)
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```

### `NULL`

Wrong:

```sql
WHERE department_id = NULL;
```

Correct:

```sql
WHERE department_id IS NULL;
```

### Important Warning

`UPDATE` અથવા `DELETE` કરતા પહેલા `WHERE` check કરો.

```sql
UPDATE employees
SET salary = 50000;
```

આ **બધા employeesની salary બદલી દેશે**.

```sql
DELETE FROM employees;
```

આ **બધા employees delete કરી દેશે**.



