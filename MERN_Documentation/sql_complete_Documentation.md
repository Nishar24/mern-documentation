# SQL — Complete Documentation

> **Format:** Hinglish Explanation → Syntax → Example → Code Explanation → Important Points → Interview Questions → Practice Questions
> **Level:** Beginner → Advanced SQL → Data Analyst / Developer

---

# 01 — Introduction to SQL

## Explanation

**SQL = Structured Query Language**

SQL ka use **relational databases** ke saath data ko:

* Store karne
* Read karne
* Update karne
* Delete karne
* Filter karne
* Analyze karne

ke liye hota hai.

Popular SQL databases:

```text
MySQL
PostgreSQL
SQL Server
Oracle
SQLite
```

---

# 02 — Database kya hai?

Database ek organized collection of data hota hai.

Example:

```text
College Database
│
├── students
├── teachers
├── courses
└── fees
```

---

# 03 — Table kya hai?

Relational database me data tables me store hota hai.

Example:

| id | name  | age | city   |
| -: | ----- | --: | ------ |
|  1 | Ali   |  20 | Delhi  |
|  2 | Rahul |  22 | Mumbai |
|  3 | Sara  |  19 | Patna  |

Yahan:

```text
Table  → students
Rows   → Records
Columns → Fields
```

---

# 04 — SQL Categories

SQL commands ko commonly in categories me divide kiya jata hai:

```text
DDL
DML
DQL
DCL
TCL
```

---

## DDL — Data Definition Language

Database structure define/change karne ke liye:

```text
CREATE
ALTER
DROP
TRUNCATE
```

---

## DML — Data Manipulation Language

Data modify karne ke liye:

```text
INSERT
UPDATE
DELETE
```

---

## DQL — Data Query Language

Data retrieve karne ke liye:

```text
SELECT
```

---

## DCL — Data Control Language

Permissions ke liye:

```text
GRANT
REVOKE
```

---

## TCL — Transaction Control Language

Transactions control karne ke liye:

```text
COMMIT
ROLLBACK
SAVEPOINT
```

---

# 05 — Database Create Karna

```sql
CREATE DATABASE college;
```

Database create karega:

```text
college
```

---

# 06 — Database Select Karna

MySQL me:

```sql
USE college;
```

Ab jo tables create karoge wo `college` database ke andar hongi.

---

# 07 — Database Delete Karna

```sql
DROP DATABASE college;
```

⚠️ Isse complete database delete ho jayega.

---

# 08 — Table Create Karna

```sql
CREATE TABLE students (
    id INT,
    name VARCHAR(100),
    age INT,
    city VARCHAR(50)
);
```

### Explanation

```text
id
→ INT

name
→ VARCHAR(100)

age
→ INT

city
→ VARCHAR(50)
```

---

# 09 — Common Data Types

## Numeric

```text
INT
BIGINT
DECIMAL
FLOAT
DOUBLE
```

## String

```text
CHAR
VARCHAR
TEXT
```

## Date/Time

```text
DATE
TIME
DATETIME
TIMESTAMP
```

## Other

```text
BOOLEAN
JSON
```

---

# 10 — Primary Key

Primary Key kisi table ke har record ko uniquely identify karta hai.

```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT
);
```

### Important

Primary Key:

* Unique hoti hai
* `NULL` nahi ho sakti
* Har record ko identify karti hai

---

# 11 — AUTO_INCREMENT

ID automatically generate karne ke liye:

```sql
CREATE TABLE students (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    age INT
);
```

Ab:

```sql
INSERT INTO students (name, age)
VALUES ('Ali', 20);
```

ID automatically generate ho jayegi.

---

# 12 — INSERT

Single record:

```sql
INSERT INTO students
(name, age, city)
VALUES
('Ali', 20, 'Delhi');
```

---

# 13 — Multiple INSERT

```sql
INSERT INTO students
(name, age, city)
VALUES
('Ali', 20, 'Delhi'),
('Rahul', 22, 'Mumbai'),
('Sara', 19, 'Patna');
```

---

# 14 — SELECT

Table ka data dekhne ke liye:

```sql
SELECT * 
FROM students;
```

`*` ka matlab all columns.

---

# 15 — Specific Columns

```sql
SELECT name, age
FROM students;
```

Sirf `name` aur `age` show honge.

---

# 16 — DISTINCT

Duplicate values remove karne ke liye:

```sql
SELECT DISTINCT city
FROM students;
```

Example output:

```text
Delhi
Mumbai
Patna
```

---

# 17 — WHERE

Data filter karne ke liye:

```sql
SELECT *
FROM students
WHERE age > 20;
```

Sirf age 20 se greater records milenge.

---

# 18 — Comparison Operators

```text
=       Equal
!=      Not Equal
<>      Not Equal
>       Greater Than
<       Less Than
>=      Greater Than or Equal
<=      Less Than or Equal
```

Example:

```sql
SELECT *
FROM students
WHERE age >= 20;
```

---

# 19 — AND

Dono conditions true honi chahiye.

```sql
SELECT *
FROM students
WHERE age > 18
AND city = 'Delhi';
```

---

# 20 — OR

Koi bhi ek condition true ho:

```sql
SELECT *
FROM students
WHERE city = 'Delhi'
OR city = 'Patna';
```

---

# 21 — NOT

Condition ko reverse karne ke liye:

```sql
SELECT *
FROM students
WHERE NOT city = 'Delhi';
```

---

# 22 — BETWEEN

Range ke andar values:

```sql
SELECT *
FROM students
WHERE age BETWEEN 20 AND 25;
```

`BETWEEN` generally both boundary values ko include karta hai.

---

# 23 — IN

Multiple values check karne ke liye:

```sql
SELECT *
FROM students
WHERE city IN ('Delhi', 'Patna');
```

Ye:

```sql
city = 'Delhi'
OR city = 'Patna'
```

jaisa kaam karta hai.

---

# 24 — NOT IN

```sql
SELECT *
FROM students
WHERE city NOT IN ('Delhi', 'Patna');
```

---

# 25 — LIKE

Pattern matching ke liye:

```sql
SELECT *
FROM students
WHERE name LIKE 'A%';
```

Meaning:

```text
A se start hone wale names
```

---

## `%`

Zero ya multiple characters represent karta hai.

```sql
LIKE 'A%'
```

A se start.

```sql
LIKE '%a'
```

a par end.

```sql
LIKE '%a%'
```

kahin bhi `a`.

---

# 26 — `_`

Single character represent karta hai.

```sql
SELECT *
FROM students
WHERE name LIKE 'A_i';
```

---

# 27 — NULL

NULL ka matlab missing/unknown value hai.

Check:

```sql
SELECT *
FROM students
WHERE city IS NULL;
```

Not NULL:

```sql
SELECT *
FROM students
WHERE city IS NOT NULL;
```

❌ Ye generally wrong hai:

```sql
WHERE city = NULL
```

---

# 28 — ORDER BY

Data sort karne ke liye:

```sql
SELECT *
FROM students
ORDER BY age;
```

Default:

```text
ASC
```

---

## Descending

```sql
SELECT *
FROM students
ORDER BY age DESC;
```

---

## Ascending

```sql
SELECT *
FROM students
ORDER BY age ASC;
```

---

# 29 — LIMIT

Limited records:

```sql
SELECT *
FROM students
LIMIT 5;
```

Top 5 records milenge.

---

# 30 — OFFSET

Pagination me useful:

```sql
SELECT *
FROM students
LIMIT 5 OFFSET 10;
```

Pehle 10 records skip karke next 5 records milenge.

---

# 31 — UPDATE

Existing data modify karne ke liye:

```sql
UPDATE students
SET age = 25
WHERE id = 1;
```

⚠️ `WHERE` bhoolne par multiple/all rows update ho sakti hain.

---

# 32 — Multiple Columns Update

```sql
UPDATE students
SET age = 25,
    city = 'Delhi'
WHERE id = 1;
```

---

# 33 — DELETE

Specific record delete:

```sql
DELETE FROM students
WHERE id = 1;
```

⚠️ `WHERE` ke bina delete dangerous ho sakta hai:

```sql
DELETE FROM students;
```

Ye table ke saare records delete kar sakta hai.

---

# 34 — DELETE vs TRUNCATE vs DROP

| Command  | Kya delete karta hai? |
| -------- | --------------------- |
| DELETE   | Selected/all rows     |
| TRUNCATE | All rows              |
| DROP     | Complete table        |

### DELETE

```sql
DELETE FROM students
WHERE id = 1;
```

### TRUNCATE

```sql
TRUNCATE TABLE students;
```

### DROP

```sql
DROP TABLE students;
```

---

# 35 — ALTER TABLE

Table structure modify karne ke liye:

```sql
ALTER TABLE students
ADD email VARCHAR(100);
```

---

# 36 — DROP COLUMN

```sql
ALTER TABLE students
DROP COLUMN email;
```

---

# 37 — MODIFY Column

MySQL me:

```sql
ALTER TABLE students
MODIFY age BIGINT;
```

---

# 38 — RENAME Column

MySQL me:

```sql
ALTER TABLE students
RENAME COLUMN name TO full_name;
```

---

# 39 — RENAME Table

```sql
RENAME TABLE students
TO student_details;
```

---

# 40 — Constraints

Constraints data par rules apply karte hain.

Important constraints:

```text
PRIMARY KEY
FOREIGN KEY
NOT NULL
UNIQUE
DEFAULT
CHECK
```

---

# 41 — NOT NULL

Field empty nahi honi chahiye:

```sql
CREATE TABLE students (
    id INT,
    name VARCHAR(100) NOT NULL
);
```

---

# 42 — UNIQUE

Duplicate values prevent karne ke liye:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);
```

---

# 43 — DEFAULT

Default value:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    country VARCHAR(50)
        DEFAULT 'India'
);
```

Agar country nahi doge to `India` use ho sakta hai.

---

# 44 — CHECK

Condition enforce karne ke liye:

```sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    age INT CHECK (age >= 18)
);
```

---

# 45 — Foreign Key

Ek table ko doosre table se relate karne ke liye Foreign Key use hoti hai.

Example:

### Customers

```sql
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100)
);
```

### Orders

```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY,
    customer_id INT,

    FOREIGN KEY (customer_id)
    REFERENCES customers(customer_id)
);
```

Relationship:

```text
customers
    ↓
customer_id
    ↑
orders
```

---

# 46 — SQL Aggregate Functions

Important aggregate functions:

```text
COUNT()
SUM()
AVG()
MIN()
MAX()
```

---

# 47 — COUNT()

Records count:

```sql
SELECT COUNT(*)
FROM students;
```

---

# 48 — SUM()

Total:

```sql
SELECT SUM(salary)
FROM employees;
```

---

# 49 — AVG()

Average:

```sql
SELECT AVG(salary)
FROM employees;
```

---

# 50 — MIN()

Minimum:

```sql
SELECT MIN(salary)
FROM employees;
```

---

# 51 — MAX()

Maximum:

```sql
SELECT MAX(salary)
FROM employees;
```

---

# 52 — GROUP BY

Similar values ko groups me divide karne ke liye.

Example:

```sql
SELECT city, COUNT(*) AS total_students
FROM students
GROUP BY city;
```

Output concept:

| city   | total_students |
| ------ | -------------: |
| Delhi  |             10 |
| Mumbai |              7 |
| Patna  |              5 |

---

# 53 — GROUP BY with SUM

```sql
SELECT department,
       SUM(salary) AS total_salary
FROM employees
GROUP BY department;
```

---

# 54 — GROUP BY with AVG

```sql
SELECT department,
       AVG(salary) AS avg_salary
FROM employees
GROUP BY department;
```

---

# 55 — HAVING

`GROUP BY` ke result ko filter karne ke liye `HAVING` use hota hai.

```sql
SELECT department,
       AVG(salary) AS avg_salary
FROM employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

### WHERE vs HAVING

```text
WHERE
↓
Rows ko filter karta hai

GROUP BY
↓
Groups banata hai

HAVING
↓
Groups ko filter karta hai
```

---

# 56 — Alias

Column/table ko temporary name dene ke liye `AS`.

```sql
SELECT
    name AS student_name,
    age AS student_age
FROM students;
```

Example:

```sql
SELECT
    AVG(salary) AS average_salary
FROM employees;
```

---

# 57 — String Functions

Important functions:

```text
CONCAT()
UPPER()
LOWER()
LENGTH()
TRIM()
SUBSTRING()
REPLACE()
```

---

# 58 — CONCAT()

```sql
SELECT CONCAT(first_name, ' ', last_name)
AS full_name
FROM employees;
```

---

# 59 — UPPER()

```sql
SELECT UPPER(name)
FROM students;
```

---

# 60 — LOWER()

```sql
SELECT LOWER(name)
FROM students;
```

---

# 61 — LENGTH()

```sql
SELECT name,
       LENGTH(name) AS name_length
FROM students;
```

---

# 62 — TRIM()

Extra spaces remove:

```sql
SELECT TRIM(name)
FROM students;
```

---

# 63 — Date Functions

Common functions:

```text
CURDATE()
NOW()
YEAR()
MONTH()
DAY()
DATEDIFF()
```

---

# 64 — Current Date

```sql
SELECT CURDATE();
```

---

# 65 — Current Date and Time

```sql
SELECT NOW();
```

---

# 66 — YEAR()

```sql
SELECT YEAR(order_date)
FROM orders;
```

---

# 67 — MONTH()

```sql
SELECT MONTH(order_date)
FROM orders;
```

---

# 68 — DATEDIFF()

Two dates ka difference:

```sql
SELECT DATEDIFF(
    '2026-08-11',
    '2026-08-01'
);
```

---

# 69 — JOINS

SQL ka **very important topic**.

JOIN ka use multiple tables ke related data ko combine karne ke liye hota hai.

Main JOIN types:

```text
INNER JOIN
LEFT JOIN
RIGHT JOIN
FULL OUTER JOIN
CROSS JOIN
SELF JOIN
```

---

# 70 — INNER JOIN

Sirf matching records:

```sql
SELECT
    customers.name,
    orders.order_id
FROM customers
INNER JOIN orders
ON customers.customer_id =
   orders.customer_id;
```

Concept:

```text
Table A
   +
Table B
   ↓
Matching records
```

---

# 71 — LEFT JOIN

Left table ke **saare records** + matching right table records.

```sql
SELECT
    customers.name,
    orders.order_id
FROM customers
LEFT JOIN orders
ON customers.customer_id =
   orders.customer_id;
```

Agar order nahi hai to order columns me `NULL` aa sakta hai.

---

# 72 — RIGHT JOIN

Right table ke saare records + matching left table records.

```sql
SELECT
    customers.name,
    orders.order_id
FROM customers
RIGHT JOIN orders
ON customers.customer_id =
   orders.customer_id;
```

---

# 73 — FULL OUTER JOIN

Dono tables ke all records, matching ho ya na ho.

Concept:

```text
LEFT records
+
Matching records
+
RIGHT-only records
```

> MySQL me `FULL OUTER JOIN` directly supported nahi hota; commonly `LEFT JOIN` + `RIGHT JOIN` ko `UNION` ke through emulate kiya jata hai.

---

# 74 — CROSS JOIN

Har row ko doosri table ki har row ke saath combine karta hai.

```sql
SELECT *
FROM students
CROSS JOIN courses;
```

Agar:

```text
Students = 3
Courses = 4
```

to result me:

```text
3 × 4 = 12
```

combinations ho sakte hain.

---

# 75 — SELF JOIN

Table ko khud ke saath join karna.

Example:

```sql
SELECT
    e.name AS employee,
    m.name AS manager
FROM employees e
LEFT JOIN employees m
ON e.manager_id = m.employee_id;
```

---

# 76 — UNION

Do SELECT queries ke results combine karta hai.

```sql
SELECT name
FROM students

UNION

SELECT name
FROM teachers;
```

`UNION` duplicate rows remove karta hai.

---

# 77 — UNION ALL

```sql
SELECT name
FROM students

UNION ALL

SELECT name
FROM teachers;
```

`UNION ALL` duplicates ko retain karta hai.

---

# 78 — Subquery

Ek query ke andar doosri query.

Example:

```sql
SELECT *
FROM employees
WHERE salary >
(
    SELECT AVG(salary)
    FROM employees
);
```

Meaning:

> Average salary se greater salary wale employees.

---

# 79 — Correlated Subquery

Inner query outer query ke current row par depend karti hai.

Example:

```sql
SELECT e1.name,
       e1.department,
       e1.salary
FROM employees e1
WHERE e1.salary >
(
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department =
          e1.department
);
```

Ye har employee ke department ki average salary ke against compare karta hai.

---

# 80 — CASE Statement

SQL me conditional logic ke liye:

```sql
SELECT
    name,
    salary,
    CASE
        WHEN salary >= 80000
            THEN 'High'
        WHEN salary >= 50000
            THEN 'Medium'
        ELSE 'Low'
    END AS salary_category
FROM employees;
```

---

# 81 — COALESCE()

NULL ki jagah alternate value:

```sql
SELECT
    name,
    COALESCE(city, 'Unknown')
FROM students;
```

Agar `city` NULL hai to `Unknown` show hoga.

---

# 82 — Views

View ek saved SQL query jaisa hota hai.

```sql
CREATE VIEW delhi_students AS
SELECT *
FROM students
WHERE city = 'Delhi';
```

Use:

```sql
SELECT *
FROM delhi_students;
```

---

# 83 — View Delete

```sql
DROP VIEW delhi_students;
```

---

# 84 — Index

Index queries ko faster bana sakta hai.

```sql
CREATE INDEX idx_email
ON users(email);
```

Check/query performance improve ho sakti hai, lekin indexes:

* Extra storage lete hain
* INSERT/UPDATE/DELETE par overhead add kar sakte hain

---

# 85 — Unique Index

```sql
CREATE UNIQUE INDEX idx_email
ON users(email);
```

Duplicate email values prevent karne me help karega.

---

# 86 — Transactions

Transaction multiple SQL operations ko ek logical unit ki tarah handle karta hai.

Example:

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

Agar problem ho:

```sql
ROLLBACK;
```

---

# 87 — ACID Properties

Transactions ke important properties:

```text
A → Atomicity
C → Consistency
I → Isolation
D → Durability
```

### Atomicity

Transaction ya to completely execute hoga ya rollback ho sakta hai.

### Consistency

Database valid state me maintain hona chahiye.

### Isolation

Concurrent transactions ek doosre ko incorrectly interfere na karein.

### Durability

Committed changes normally persist rehte hain.

---

# 88 — Normalization

Normalization database ko efficiently organize karne ka process hai.

Main normal forms:

```text
1NF
2NF
3NF
BCNF
```

Purpose:

* Data redundancy reduce karna
* Update anomalies reduce karna
* Data consistency improve karna

---

# 89 — 1NF

Table me:

* Atomic values hone chahiye
* Repeating groups avoid karne chahiye

❌

| Student | Phones     |
| ------- | ---------- |
| Ali     | 9999, 8888 |

Better:

| Student | Phone |
| ------- | ----- |
| Ali     | 9999  |
| Ali     | 8888  |

---

# 90 — 2NF

2NF ke liye:

* 1NF satisfy hona chahiye
* Partial dependency remove honi chahiye

Ye mainly composite primary key wale scenarios me important hota hai.

---

# 91 — 3NF

3NF me:

* 2NF satisfy hona chahiye
* Transitive dependency remove karni chahiye

Simple idea:

```text
Primary Key
    ↓
Directly dependent attributes
```

Unnecessary indirect dependency avoid karna.

---

# 92 — Stored Procedure

Stored procedure database me stored SQL statements ka reusable group hota hai.

MySQL example:

```sql
DELIMITER //

CREATE PROCEDURE GetStudents()
BEGIN
    SELECT *
    FROM students;
END //

DELIMITER ;
```

Run:

```sql
CALL GetStudents();
```

---

# 93 — SQL Functions

Database me reusable functions bhi create kiye ja sakte hain.

Example concept:

```sql
CREATE FUNCTION ...
```

Functions value return karti hain, jabki stored procedures ka purpose broader ho sakta hai.

---

# 94 — Trigger

Trigger kisi database event ke response me automatically execute ho sakta hai.

Example events:

```text
INSERT
UPDATE
DELETE
```

Concept:

```sql
CREATE TRIGGER ...
```

Example use cases:

* Audit logs
* Automatic timestamps
* Validation/business rules

---

# 95 — SQL Query Execution Order

Ye **interview ke liye bahut important** hai.

Query:

```sql
SELECT department,
       AVG(salary) AS avg_salary
FROM employees
WHERE salary > 30000
GROUP BY department
HAVING AVG(salary) > 50000
ORDER BY avg_salary DESC
LIMIT 5;
```

Logical execution order roughly:

```text
FROM
↓
WHERE
↓
GROUP BY
↓
HAVING
↓
SELECT
↓
ORDER BY
↓
LIMIT
```

> SQL ko hum generally `SELECT` se likhte hain, lekin logical processing order alag hota hai.

---

# 96 — WHERE vs HAVING

| WHERE                                                           | HAVING                              |
| --------------------------------------------------------------- | ----------------------------------- |
| Rows filter karta hai                                           | Groups filter karta hai             |
| GROUP BY se pehle logically apply hota hai                      | GROUP BY ke baad                    |
| Aggregate result ko directly filter karne ke liye normally nahi | Aggregate conditions ke liye useful |

Example:

```sql
WHERE salary > 50000
```

vs

```sql
HAVING AVG(salary) > 50000
```

---

# 97 — JOIN vs UNION

### JOIN

Columns ko combine karta hai.

```text
Table A + Table B
→ More columns
```

### UNION

Rows/results ko combine karta hai.

```text
Query A
+
Query B
→ More rows
```

---

# 98 — DELETE vs TRUNCATE vs DROP

### DELETE

```sql
DELETE FROM students
WHERE id = 5;
```

Specific rows delete kar sakta hai.

### TRUNCATE

```sql
TRUNCATE TABLE students;
```

Table ke all rows remove karta hai.

### DROP

```sql
DROP TABLE students;
```

Table structure + data remove karta hai.

---

# 99 — SQL Injection

SQL Injection ek security vulnerability hai jisme attacker malicious SQL input ke through query ka behavior manipulate karne ki koshish karta hai.

❌ User input ko directly query string me concatenate nahi karna chahiye.

Application side par:

* Parameterized queries
* Prepared statements
* Proper validation

use karna chahiye.

---

# 100 — SQL with Python

Data Analyst role me Python se SQL databases connect kiye ja sakte hain.

Common libraries:

```text
mysql-connector-python
SQLAlchemy
pymysql
```

Pandas ke saath:

```python
pd.read_sql()
```

use karke SQL query ka result DataFrame me load kar sakte ho.

---

# 101 — SQL with Power BI

Power BI me SQL database se data import/connect karke:

```text
SQL Database
      ↓
Power BI
      ↓
Power Query
      ↓
Data Model
      ↓
DAX
      ↓
Dashboard
```

---

# 102 — Data Analyst ke liye Important SQL Topics

```text
SELECT
WHERE
DISTINCT
ORDER BY
LIMIT
GROUP BY
HAVING

COUNT
SUM
AVG
MIN
MAX

CASE
COALESCE

LIKE
IN
BETWEEN
IS NULL

INNER JOIN
LEFT JOIN
RIGHT JOIN
SELF JOIN

Subqueries
CTEs
Window Functions
Aggregation
Indexes
Views
Transactions
```

---

# 103 — CTE

CTE = **Common Table Expression**

Complex query ko readable banane ke liye useful hai.

```sql
WITH high_salary AS (
    SELECT *
    FROM employees
    WHERE salary > 50000
)

SELECT *
FROM high_salary;
```

CTE ka naam:

```text
high_salary
```

---

# 104 — Multiple CTEs

```sql
WITH sales_data AS (

    SELECT *
    FROM sales

),

high_sales AS (

    SELECT *
    FROM sales_data
    WHERE amount > 10000

)

SELECT *
FROM high_sales;
```

---

# 105 — Window Functions

Window functions **bahut important Advanced SQL topic** hain.

Ye rows ko collapse kiye bina calculation karte hain.

Common functions:

```text
ROW_NUMBER()
RANK()
DENSE_RANK()
LAG()
LEAD()
SUM() OVER()
AVG() OVER()
```

---

# 106 — ROW_NUMBER()

```sql
SELECT
    name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS row_num
FROM employees;
```

Har row ko unique sequential number milega.

---

# 107 — RANK()

```sql
SELECT
    name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Same salary ko same rank mil sakti hai aur gaps aa sakte hain.

---

# 108 — DENSE_RANK()

```sql
SELECT
    name,
    salary,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM employees;
```

Same salary ko same rank milegi, lekin rank gaps nahi honge.

---

# 109 — ROW_NUMBER vs RANK vs DENSE_RANK

Example salaries:

```text
100
100
90
80
```

### ROW_NUMBER

```text
1
2
3
4
```

### RANK

```text
1
1
3
4
```

### DENSE_RANK

```text
1
1
2
3
```

---

# 110 — PARTITION BY

Window function ko groups ke andar calculate karne ke liye:

```sql
SELECT
    name,
    department,
    salary,

    RANK() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS dept_rank

FROM employees;
```

Har department ka separate ranking milega.

---

# 111 — LAG()

Previous row ki value access karne ke liye:

```sql
SELECT
    date,
    price,

    LAG(price) OVER (
        ORDER BY date
    ) AS previous_price

FROM stock_prices;
```

---

# 112 — LEAD()

Next row ki value:

```sql
SELECT
    date,
    price,

    LEAD(price) OVER (
        ORDER BY date
    ) AS next_price

FROM stock_prices;
```

---

# 113 — Running Total

```sql
SELECT
    date,
    amount,

    SUM(amount) OVER (
        ORDER BY date
    ) AS running_total

FROM sales;
```

---

# 114 — Top N per Group

Example: har department ke top 3 employees.

```sql
WITH ranked_employees AS (

    SELECT
        name,
        department,
        salary,

        ROW_NUMBER() OVER (
            PARTITION BY department
            ORDER BY salary DESC
        ) AS rn

    FROM employees

)

SELECT *
FROM ranked_employees
WHERE rn <= 3;
```

---

# 115 — Second Highest Salary

Simple approach:

```sql
SELECT MAX(salary) AS second_highest
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
);
```

Window function approach:

```sql
WITH ranked AS (

    SELECT
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS rnk
    FROM employees

)

SELECT salary
FROM ranked
WHERE rnk = 2;
```

---

# 116 — Duplicate Records Find Karna

Example:

```sql
SELECT
    email,
    COUNT(*) AS total
FROM users
GROUP BY email
HAVING COUNT(*) > 1;
```

Duplicate emails mil jayenge.

---

# 117 — Duplicate Records Remove Karna

Actual deletion se pehle duplicate identification aur backup/testing zaroor karo.

Window-function based approach:

```sql
WITH duplicates AS (

    SELECT
        id,
        ROW_NUMBER() OVER (
            PARTITION BY email
            ORDER BY id
        ) AS rn
    FROM users

)

DELETE FROM users
WHERE id IN (
    SELECT id
    FROM duplicates
    WHERE rn > 1
);
```

> Exact syntax database engine ke according vary kar sakti hai; production me deletion se pehle query ko carefully test karna chahiye.

---

# 118 — SQL Interview Questions

### Q1. SQL kya hai?

**Answer:**
SQL ek language hai jo relational databases me data ko query aur manipulate karne ke liye use hoti hai.

### Q2. Primary Key kya hai?

**Answer:**
Primary Key table ke har record ko uniquely identify karti hai aur NULL nahi hoti.

### Q3. Foreign Key kya hai?

**Answer:**
Foreign Key ek table ke column ko doosri table ke candidate/primary key se relate karti hai.

### Q4. WHERE aur HAVING me difference?

**Answer:**
`WHERE` rows ko filter karta hai, jabki `HAVING` grouped/aggregated results ko filter karne ke liye use hota hai.

### Q5. DELETE, TRUNCATE aur DROP me difference?

**Answer:**

```text
DELETE
→ Rows delete

TRUNCATE
→ All rows remove

DROP
→ Table structure + data remove
```

### Q6. INNER JOIN kya karta hai?

**Answer:**
Dono tables ke matching records return karta hai.

### Q7. LEFT JOIN kya karta hai?

**Answer:**
Left table ke saare records aur right table ke matching records return karta hai.

### Q8. UNION vs UNION ALL?

**Answer:**
`UNION` duplicate rows remove karta hai, jabki `UNION ALL` duplicates ko retain karta hai.

### Q9. GROUP BY kya karta hai?

**Answer:**
Same values ko groups me divide karta hai aur aggregate functions ke saath commonly use hota hai.

### Q10. Index kya hai?

**Answer:**
Index query performance improve karne ke liye use hone wala data structure hai, lekin additional storage aur write overhead bhi ho sakta hai.

### Q11. Subquery kya hai?

**Answer:**
Ek SQL query ke andar execute hone wali doosri query ko subquery kehte hain.

### Q12. CTE kya hai?

**Answer:**
CTE ek temporary named result set hai jo `WITH` clause se define hota hai aur complex queries ko readable banata hai.

### Q13. Window Function kya hai?

**Answer:**
Window function rows ko collapse kiye bina related rows ke set par calculation perform karta hai.

### Q14. RANK aur DENSE_RANK me difference?

**Answer:**
`RANK()` ties ke baad rank gaps create kar sakta hai, jabki `DENSE_RANK()` gaps nahi create karta.

### Q15. SQL query ka logical execution order?

**Answer:**

```text
FROM
↓
WHERE
↓
GROUP BY
↓
HAVING
↓
SELECT
↓
ORDER BY
↓
LIMIT
```

---

# 119 — SQL Practice Questions

## Beginner

### Q1

`students` table create karo.

### Q2

10 students insert karo.

### Q3

Saare students show karo.

### Q4

Sirf Delhi ke students show karo.

### Q5

Age 20 se greater students find karo.

### Q6

Unique cities find karo.

### Q7

Students ko age descending order me show karo.

### Q8

Top 5 students show karo.

---

## Intermediate

### Q9

City-wise student count nikalo.

### Q10

Department-wise average salary nikalo.

### Q11

Jin departments me average salary 50,000 se greater hai unhe find karo.

### Q12

Employees ki maximum salary find karo.

### Q13

Second highest salary find karo.

### Q14

Duplicate emails find karo.

### Q15

Employees ko salary categories me divide karo using `CASE`.

### Q16

Customers aur orders ko `INNER JOIN` karo.

### Q17

Aise customers find karo jinhone koi order nahi kiya.

**Hint:** `LEFT JOIN + IS NULL`

---

## Advanced

### Q18

Har department ka highest-paid employee find karo.

### Q19

Har department ke top 3 employees find karo.

### Q20

Employee ki salary ko department average salary se compare karo.

### Q21

Previous month's sales find karo using `LAG()`.

### Q22

Running sales total calculate karo.

### Q23

Monthly sales growth calculate karo.

### Q24

Duplicate records identify aur safely remove karo.

### Q25

CTE use karke complex query solve karo.

### Q26

`ROW_NUMBER()`, `RANK()` aur `DENSE_RANK()` ka practical difference demonstrate karo.

---

# 120 — SQL Complete Revision

```text
SQL
│
├── Database
│
├── DDL
│   ├── CREATE
│   ├── ALTER
│   ├── DROP
│   └── TRUNCATE
│
├── DML
│   ├── INSERT
│   ├── UPDATE
│   └── DELETE
│
├── DQL
│   └── SELECT
│
├── Filtering
│   ├── WHERE
│   ├── AND
│   ├── OR
│   ├── IN
│   ├── BETWEEN
│   ├── LIKE
│   └── NULL
│
├── Aggregation
│   ├── COUNT
│   ├── SUM
│   ├── AVG
│   ├── MIN
│   └── MAX
│
├── GROUP BY
├── HAVING
├── ORDER BY
├── LIMIT
│
├── JOINs
│   ├── INNER
│   ├── LEFT
│   ├── RIGHT
│   ├── FULL
│   ├── CROSS
│   └── SELF
│
├── Subqueries
├── CTE
├── CASE
├── COALESCE
│
├── Window Functions
│   ├── ROW_NUMBER
│   ├── RANK
│   ├── DENSE_RANK
│   ├── LAG
│   ├── LEAD
│   └── PARTITION BY
│
├── Views
├── Indexes
├── Transactions
├── ACID
├── Normalization
├── Stored Procedures
├── Functions
└── Triggers
```

---

# 121 — Data Analyst ke liye SQL Learning Flow

```text
SELECT
   ↓
WHERE
   ↓
ORDER BY
   ↓
GROUP BY
   ↓
HAVING
   ↓
Aggregate Functions
   ↓
JOINs
   ↓
CASE
   ↓
Subqueries
   ↓
CTEs
   ↓
Window Functions
   ↓
Advanced SQL
```

### Sabse zyada focus karo:

```text
SELECT
WHERE
GROUP BY
HAVING
JOINs
CASE
Subqueries
CTEs
Window Functions
LAG / LEAD
ROW_NUMBER
RANK
DENSE_RANK
```

Ye topics **Data Analyst interviews aur practical SQL work** ke liye especially important hain.
