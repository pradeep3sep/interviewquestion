### What is a Database?
A database is a container that stores related data in an organized way. In MySQL, a database holds one or more tables.

Think of it like:

#### Folder analogy:
- A database is like a folder.
- Each table is a file inside that folder.
- The rows in the table are like the content inside each file.

#### Excel analogy:
- A database is like an Excel workbook.
- Each table is a separate sheet inside that workbook.
- Each row in the table is like a row in Excel.

<br>

> ### How do you connect a MySQL database with Node.js?

Use the **`mysql2` package**, which supports promises, connection pools, and prepared statements. [MySQL2 documentation](https://sidorares.github.io/node-mysql2/docs)

<details>

1. **Install the driver:**

   ```bash
   npm install mysql2
   ```

2. **Create a `.env` file** with credentials for an existing MySQL database and user:

   ```dotenv
   DB_HOST=localhost
   DB_PORT=3306
   DB_USER=app_user
   DB_PASSWORD=your_password
   DB_NAME=my_database
   ```

   Keep this file out of version control.

3. **Create `database.cjs`:**

   ```js
   const mysql = require('mysql2/promise');

   const pool = mysql.createPool({
     host: process.env.DB_HOST,
     port: Number(process.env.DB_PORT || 3306),
     user: process.env.DB_USER,
     password: process.env.DB_PASSWORD,
     database: process.env.DB_NAME,
     connectionLimit: 10
   });

   async function main() {
     try {
       // Executes a query to verify the connection.
       const [rows] = await pool.execute(
         'SELECT ? AS message',
         ['Connected to MySQL!']
       );

       console.log(rows[0].message);
     } catch (error) {
       console.error('Database operation failed:', error.message);
       process.exitCode = 1;
     } finally {
       await pool.end();
     }
   }

   main().catch(console.error);
   ```

4. **Run with a current Node.js version:**

   ```bash
   node --env-file=.env database.cjs
   ```

The pool opens connections as needed and reuses them. Calling `pool.execute()` automatically acquires and releases a connection. Use `?` placeholders for data values instead of inserting user input into SQL strings.

For a web server, keep one shared pool and call `pool.end()` during shutdown, rather than after each request.

</details>

<br>

> ### What’s the role of ORM in Node.js?

An **ORM (Object-Relational Mapper)** connects your Node.js application’s objects and models to relational database tables. It translates operations such as creating, finding, and updating records into SQL.

For example, with a `Sequelize` model named `User`:

<details>

```js
const users = await User.findAll({
  where: { active: true }
});
```

This produces a query conceptually like:

```sql
SELECT * FROM users WHERE active = true;
```

An ORM commonly helps with:

- **Models:** Define how application data maps to tables and columns.
- **CRUD operations:** Create, read, update, and delete records.
- **Relationships:** Represent associations, such as users having many posts.
- **Migrations:** Manage database schema changes.
- **Transactions:** Group operations so they succeed or fail together.

Examples used with Node.js include **Sequelize, TypeORM, and Prisma**.

Compared with using a driver such as `mysql2` directly, an ORM adds a higher-level interface and reduces repetitive database code. You still need to understand SQL, indexes, and query performance; complex operations may benefit from raw SQL.

ORMs can help parameterize queries, but unsafe raw SQL can still introduce SQL injection vulnerabilities.

</details>

<br>

**Notes**
- When we get the two table, first thing definately be JOIN of table
- Jab bhi data filter ki need ho to, then we use the WHERE
- To add string like 'he's' we add like 'he\'s'. Use the singla and double quote combination 

<br>

> ### How will you check and optimize the SQL Query

**Optimization**
1. use indexing, which can be single or multiple
2. Avoid using SELECT *, use SELECT name,id

<br>

For checking the query
1. Use the EXPLAIN ANALYSE on top of query

```sql
EXPLAIN ANALYSE
SELECT * FROM users
```

<br>

> ### For the database
```sql
SHOW DATABASES;  -- to show all the databases
CREATE DATABASE <database-name>; -- create the particluar database
DROP DATABASE <database-name>; -- To drop or delete a database:
USE <database-name>; -- To use a database or to go into particluar database
SELECT DATABASE(); -- To check which database you are working or which you have selected
```

<br>

> ### Data Types
```sql
-- for Date and Time
DATE  -- for date, format is yyyy-mm-dd
TIME -- for time
DATETIME -- for both date and time
SELECT CURTIME();    -- for cureent time
SELECT CURDATE();    -- for current date
SELECT NOW();        -- for current time stamp
eg INSERT INTO people (name, birthdate, birthtime, birthdt) VALUES ('Hazel', CURDATE(), CURTIME(), NOW());

-- below is to get day,date,month from timestamp
SELECT birthdate, DAY(birthdate), DAYOFWEEK(birthdate), DAYOFYEAR(birthdate) FROM people;
SELECT birthdate, MONTHNAME(birthdate), YEAR(birthdate) FROM people;
SELECT birthdt, MONTH(birthdt), DAY(birthdt), HOUR(birthdt), MINUTE(birthdt) FROM people;
SELECT birthdate, DATE_FORMAT(birthdate, '%a %b %D') FROM people;
SELECT birthdt, DATE_FORMAT(birthdt, 'BORN ON: %r') FROM people;
```
<br>

> ### Create a Table

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    gender ENUM('Male', 'Female', 'Other'),
    date_of_birth DATE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

<br>

> ### Data Types Explained

- **INT** : Integer type, used for whole numbers.
- **VARCHAR(100)** : Variable-length string, up to 100 characters.
- **ENUM** : A string object with a value chosen from a list of permitted values.
- **DATE** : Stores date values.
- **TIMESTAMP** : Stores date and time, automatically set to the current timestamp.
- **BOOLEAN** : Stores TRUE or FALSE values.
- **DECIMAL(10, 2)** : Stores exact numeric data values, useful for financial data. The first number is the total number of digits, and the second is the number of digits after the decimal point.
- **UNSIGNED** : means number can not be negative, if used it also increased efficiency

<br>

> ### Constraints Explained

- **AUTO\_INCREMENT** : Automatically generates a unique number for each row.
- **PRIMARY KEY** : Uniquely identifies each row in the table. PRIMARY KEY means that column should be unique (we don't require NOT NULL in primary key)
- **NOT NULL** : Ensures a column cannot have a NULL value.
- **UNIQUE** : Ensures all values in a column are different.
- **DEFAULT** : Sets a default value for a column if no value is provided.
    ```sql
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE
    ```

- **Check** - It checks the condition, on the basis of true(1) or false(0) runs the value
    ```sql
    CREATE TABLE users (
        username VARCHAR(20) NOT NULL,
        age INT CHECK (age > 0)
    );

    CREATE TABLE palindromes (
        word VARCHAR(100) CHECK(REVERSE(word) = word)
    )
    ```

<br>

> ### Selecting Data from a Table

```sql
SELECT * FROM users;

SELECT name, email FROM users;
```
<br>

> ### To get value of id having value NULL

```sql
SELECT name FROM Customer WHERE referee_id != 2 OR referee_id IS NULL
```

<br>

> ### Renaming a Table

```sql
RENAME TABLE users TO customers;
```

To rename it back:

```sql
RENAME TABLE customers TO users;
```
<br>

> ### Altering a Table

ALTER TABLE - is used to add, delete, or modify columns in an existing table, also used to add and drop various constraints on an existing table.

<br>

#### 1. Add a Column

```sql
ALTER TABLE users
ADD COLUMN is_active BOOLEAN DEFAULT TRUE;
```

`Keep in mind here true will be shown as 1 in is_active column`

<br>

#### 2. Drop a Column

```sql
ALTER TABLE users
DROP COLUMN is_active;
```
<br>

#### 3. Modify a Column Type

```sql
ALTER TABLE users
MODIFY COLUMN name VARCHAR(150);
```
<br>

#### 4. Move a Column to the First Position

To move a column (e.g., email) to the first position:

```sql
ALTER TABLE users
MODIFY COLUMN email VARCHAR(100) FIRST;
```
<br>

#### 5. Move a Column After Another Column

To move a column after another column (e.g., move gender after name):

```sql
ALTER TABLE users
MODIFY COLUMN gender ENUM('Male', 'Female', 'Other')
AFTER name;
```
<br>

#### 6. Add Multiple Columns

```sql
ALTER TABLE users
ADD COLUMN phone VARCHAR(15),
ADD COLUMN city VARCHAR(100);
```
<br>

#### 7. Rename a Column

```sql
ALTER TABLE users
RENAME COLUMN phone TO mobile_number;
```

<br>

> ### What is the difference between RANK(), DENSE_RANK(), and ROW_NUMBER()

| Function       | Description                                                         | Handles duplicates              |
| -------------- | ------------------------------------------------------------------- | ------------------------------- |
| `ROW_NUMBER()` | Assigns a unique sequential number to every row.                    | Always gives different numbers. |
| `RANK()`       | Assigns the same rank to duplicate values, but skips the next rank. | Same rank, skips numbers.       |
| `DENSE_RANK()` | Assigns the same rank to duplicate values without skipping numbers. | Same rank, no gaps.             |

**Example:** Suppose employee salaries are 10000, 9000, 9000, 8000.

| Salary | ROW_NUMBER() | RANK() | DENSE_RANK() |
| ------ | ------------ | ------ | ------------ |
| 10000  | 1            | 1      | 1            |
| 9000   | 2            | 2      | 2            |
| 9000   | 3            | 2      | 2            |
| 8000   | 4            | 4      | 3            |

<br>

#### **SQL Query**

```sql
SELECT
    employee_name,
    salary,
    ROW_NUMBER() OVER (ORDER BY salary DESC) AS row_num,
    RANK() OVER (ORDER BY salary DESC) AS rank_num,
    DENSE_RANK() OVER (ORDER BY salary DESC) AS dense_rank_num
FROM employees;
```
<br>

> ### ALTER vs UPDATE

1. `ALTER` is a DDL (Data Definition Language) command.

It is used when you want to modify the table structure, such as:

- Adding a new column.
- Removing a column.
- Changing a column's datatype.
- Renaming a column.
- Adding constraints.

<br>

2. `UPDATE` is a DML (Data Manipulation Language) command.

It is used to modify existing records in a table without changing its structure.

Examples:

Update multiple columns:

```sql
UPDATE users
SET name = 'Amit Kumar',
    email = 'amit123@gmail.com'
WHERE id = 1;
```

**Key Differences**

| Feature                 | ALTER                  | UPDATE               |
| ----------------------- | ---------------------- | -------------------- |
| Category                | DDL                    | DML                  |
| Purpose                 | Modify table structure | Modify table data    |
| Changes columns         | Yes                    | No                   |
| Changes existing values | No                     | Yes                  |
| WHERE condition         | Generally not used     | Supported            |
| Example                 | Add a column           | Change a user's name |

<br>


<br>

> ### Insert Row Without Specifying Column Names (Full Row Insert)

This method requires you to provide values for all columns in order, except columns with default values or AUTO\_INCREMENT.

```sql
INSERT INTO users VALUES
(1, 'Alice', 'alice@example.com',
'Female', '1995-05-14', DEFAULT);
```

**Not recommended if your table structure might change later (e.g., new columns added later).**

<br>

> ### Insert by Specifying Column Names (Best Practice)

**This method is safer and more readable. You only insert into specific columns.**

```sql
INSERT INTO users
(name, email, gender, date_of_birth)
VALUES
('Bob', 'bob@example.com',
'Male', '1990-11-23');
```

#### Insert Multiple Rows at Once

You can insert multiple rows in a single query.

```sql
INSERT INTO users
(name, email, gender, date_of_birth)
VALUES
('Bob', 'bob@example.com',
'Male', '1990-11-23'),
('Charlie', 'charlie@example.com',
'Other', '1988-02-17');
```

The remaining columns like id (which is AUTO\_INCREMENT) and created\_at (which has a default value) are automatically handled by MySQL.

<br>

> ### Filtering Rows with WHERE and Equal

```sql
SELECT * FROM users
WHERE gender = 'Male';


-- Not Equal To
SELECT * FROM users
WHERE gender != 'Female';
-- OR

SELECT * FROM users
WHERE gender <> 'Female';

-- Greater Than / Less Than
SELECT * FROM users
WHERE date_of_birth < '1995-01-01';

SELECT * FROM users
WHERE id > 10;

SELECT * FROM users
WHERE id >= 5;

SELECT * FROM users
WHERE id <= 20;

-- IS NULL and IS NOT NULL
SELECT * FROM users
WHERE date_of_birth IS NULL;

SELECT * FROM users
WHERE date_of_birth IS NOT NULL;

-- BETWEEN
SELECT * FROM users
WHERE date_of_birth BETWEEN
'1990-01-01' AND '2000-12-31';


-- Pattern Matching & Sorting

-- 1. IN
SELECT * FROM users
WHERE gender IN ('Male', 'Other');

-- 2. LIKE (Pattern Matching)
SELECT * FROM users
WHERE name LIKE 'A%';
-- Starts with A

SELECT * FROM users
WHERE name LIKE '%a';
-- Ends with a

SELECT * FROM users
WHERE name LIKE '%li%';
-- Contains 'li'
```

<br>

### AND / OR

```sql
SELECT * FROM users
WHERE gender = 'Female'
AND date_of_birth > '1990-01-01';

SELECT * FROM users
WHERE gender = 'Male'
OR gender = 'Other';
```

<br>

### ORDER BY

```sql
SELECT * FROM users
ORDER BY date_of_birth ASC;

SELECT * FROM users
ORDER BY name DESC;

SELECT <column1_name>,<column2_name> FROM <table_name> ORDER BY 2   -- means sort the column2
SELECT <column1_name>,<column2_name> FROM <table_name> ORDER BY <column1_name>,<column2_name>   -- means sort by column1 and when column1 have 2 values then sort it by column 2
```

<br>

> ### To select unique value from column

```sql
SELECT DISTINCT <column_name> FROM <table_name>
SELECT DISTINCT <column1_name>,<column2_name> FROM <table_name>  -- for distinct combination if column1 and column2
```

**NOTE:** Keep in mind unique is used while creating the table while distinct by getting value from the table ie using the select

<br>

### LIMIT

```sql
SELECT * FROM users LIMIT 5;
-- Top 5 rows

SELECT * FROM users LIMIT 10 OFFSET 5;
-- Skip first 5 rows

SELECT * FROM users LIMIT 5, 10;
-- Get 10 rows
-- starting from the 6th row
```

<br>

### UPDATE - Modifying Existing Data - Keep in mind WHERE is important

```sql
UPDATE table_name
SET column1 = value1, column2 = value2
WHERE condition;
```

```sql
UPDATE users
SET name = 'Alicia'
WHERE id = 1;
```

#### Example: Update Multiple Columns

```sql
UPDATE users
SET name = 'Robert', email = 'robert@example.com'
WHERE id = 2;
```

#### Without WHERE Clause (Warning)

```sql
UPDATE users
SET gender = 'Other';
```

**This updates every row in the table. Be very careful when omitting the WHERE clause.**

#### eg Increase salary by ₹ 10,000 for all users whose salary is less than ₹ 60,000.

```sql
UPDATE users
SET salary = salary + 10000
WHERE salary < 60000;
```


```sql
-- keep in mind below is for joining the string, above was for number
UPDATE users SET name = concat('pradeep', name) WHERE id = 1;
```

<br>

### DELETE - Removing Data from a Table

```sql
DELETE FROM table_name
WHERE condition;
```

```sql
DELETE FROM users WHERE id = 3;

-- Delete Multiple Rows
DELETE FROM users WHERE gender = 'Other';

-- Delete All Rows (but keep table structure)
DELETE FROM users;

-- Drop the Entire Table (use with caution)
DROP TABLE users;
-- This removes the table structure and all data permanently.
```

<br>

### Best Practices

- Always use WHERE unless you're intentionally deleting everything.

- Run a SELECT query with the same condition first before deleting data.

- Always back up important data before performing destructive operations.


<br>

> ### MySQL Constraints

<br>

### 1. UNIQUE Constraint

Ensures that all values in a column are different.

#### Example (during table creation):

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE
);
```

#### Add UNIQUE using ALTER TABLE:

```sql
ALTER TABLE users
ADD CONSTRAINT unique_email
UNIQUE (email);
```

<br>

### 2. NOT NULL Constraint

Ensures that a column cannot contain NULL values.


```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

#### Change an existing column to NOT NULL:

```sql
ALTER TABLE users
MODIFY COLUMN name
VARCHAR(100) NOT NULL;
```

#### Make a column nullable again:

```sql
ALTER TABLE users
MODIFY COLUMN name
VARCHAR(100) NULL;
```

<br>

### 3. CHECK Constraint

Ensures that values in a column satisfy a specific condition.

#### Example: Allow only dates of birth after Jan 1, 2000

```sql
ALTER TABLE users
ADD CONSTRAINT chk_dob
CHECK (date_of_birth > '2000-01-01');
```

Naming the constraint (chk\_dob) helps if you want to drop it later.

<br>

### 4. DEFAULT Constraint

Sets a default value for a column if none is provided during insert.

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    is_active BOOLEAN DEFAULT TRUE
);
```

<br>

### Named Constraints - named constraints provide the named failed case, otherwise if we don't use it will show table_1 or table_2 failed

```sql
CREATE TABLE users2 (
    username VARCHAR(20) NOT NULL,
    age INT,
    CONSTRAINT age_not_negative CHECK (age >= 0)
);

CREATE TABLE palindromes2 (
  word VARCHAR(100),
  CONSTRAINT word_is_palindrome CHECK(REVERSE(word) = word)
);

-- Constraint with combination unique
CREATE TABLE companies (
    name VARCHAR(255) NOT NULL,
    address VARCHAR(255) NOT NULL,
    CONSTRAINT name_address UNIQUE (name , address)
);

CREATE TABLE houses (
  purchase_price INT NOT NULL,
  sale_price INT NOT NULL,
  CONSTRAINT sprice_gt_pprice CHECK(sale_price >= purchase_price)
);
```

<br>

### 5. PRIMARY KEY Constraint

Uniquely identifies each row. Must be NOT NULL and UNIQUE.

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    name VARCHAR(100)
);
```
<br>

#### Add later with ALTER TABLE:

```sql
ALTER TABLE users
ADD PRIMARY KEY (id);
```

<br>

### 6. AUTO_INCREMENT

Used with PRIMARY KEY to automatically assign the next number.

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);
```

<br>

> ### SQL Functions (MySQL)

### COUNT()

```sql
SELECT COUNT(*) FROM users;
```

Count users who are Female:

```sql
SELECT COUNT(*) FROM users WHERE gender = 'Female';
```

#### Important SQL concept

Remember this difference:

Without GROUP BY:

```sql
SELECT COUNT(customer_id)
FROM Visits;
```

Returns one total count.

With GROUP BY:

```sql
SELECT customer_id, COUNT(customer_id)
FROM Visits
GROUP BY customer_id;
```

Returns the count separately for each customer.

Interview tip: Whenever you want to calculate `COUNT()`, `SUM()`, or `AVG()` separately for each category, customer, department, etc., think about using `GROUP BY`.

<br>

### MIN() and MAX()

```sql
SELECT MIN(salary) AS min_salary,
MAX(salary) AS max_salary
FROM users;
```

<br>

### SUM()

```sql
SELECT SUM(salary) AS total_payroll FROM users;
```

<br>

### AVG()

```sql
SELECT AVG(salary) AS avg_salary FROM users;
```

<br>

> ### Grouping with GROUP BY

```sql
SELECT gender,
AVG(salary) AS avg_salary
FROM users
GROUP BY gender;
```

1. Every non-aggregated SELECT column must be in GROUP BY

```sql
SELECT name, AVG(salary)
FROM users
GROUP BY date_of_birth;
```

Why incorrect? Because multiple users can have the same date of birth, and SQL doesn't know which name to return.

```sql
SELECT date_of_birth, AVG(salary)
FROM users
GROUP BY date_of_birth;
```

2. Understand aggregate functions

```sql
SELECT
    gender,
    COUNT(*) AS total_users,
    AVG(salary) AS avg_salary,
    MAX(salary) AS highest_salary
FROM users
GROUP BY gender;
```

3. Use WHERE before GROUP BY

```sql
SELECT gender, AVG(salary)
FROM users
WHERE salary > 30000
GROUP BY gender;
```

4. Use HAVING to filter grouped results

```sql
SELECT gender, AVG(salary) AS avg_salary
FROM users
GROUP BY gender
HAVING AVG(salary) > 50000;
```

<br>

> ### PARTITION 

`PARTITION BY` **is used with window functions to divide rows into groups without combining them into a single row.**

Think of it as `GROUP BY`, but instead of reducing the number of rows, it `keeps all the original rows`.

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    department VARCHAR(50),
    salary INT
);

INSERT INTO employees (id, name, department, salary)
VALUES
(1, 'Rahul', 'IT', 50000),
(2, 'Amit', 'IT', 60000),
(3, 'Priya', 'HR', 40000),
(4, 'Neha', 'HR', 45000),
(5, 'Raj', 'IT', 70000),
(6, 'Sneha', 'Finance', 55000),
(7, 'Vikas', 'Finance', 65000),
(8, 'Pooja', 'HR', 50000),
(9, 'Karan', 'IT', 80000),
(10, 'Anjali', 'Finance', 75000);

SELECT * FROM employees ORDER BY department;
```

Gives

```
+----+--------+------------+--------+
| id | name   | department | salary |
+----+--------+------------+--------+
|  6 | Sneha  | Finance    |  55000 |
|  7 | Vikas  | Finance    |  65000 |
| 10 | Anjali | Finance    |  75000 |
|  3 | Priya  | HR         |  40000 |
|  4 | Neha   | HR         |  45000 |
|  8 | Pooja  | HR         |  50000 |
|  1 | Rahul  | IT         |  50000 |
|  2 | Amit   | IT         |  60000 |
|  5 | Raj    | IT         |  70000 |
|  9 | Karan  | IT         |  80000 |
+----+--------+------------+--------+
```

**Suppose we want the rank on the basis of department means same department will get same rank and other department will get rank on the basis of sorting**

```sql
SELECT name, department, salary , DENSE_RANK() OVER(ORDER BY department) AS dRank FROM employees ORDER BY department;
```

```
+--------+------------+--------+-------+
| name   | department | salary | dRank |
+--------+------------+--------+-------+
| Sneha  | Finance    |  55000 |     1 |
| Vikas  | Finance    |  65000 |     1 |
| Anjali | Finance    |  75000 |     1 |
| Priya  | HR         |  40000 |     2 |
| Neha   | HR         |  45000 |     2 |
| Pooja  | HR         |  50000 |     2 |
| Rahul  | IT         |  50000 |     3 |
| Amit   | IT         |  60000 |     3 |
| Raj    | IT         |  70000 |     3 |
| Karan  | IT         |  80000 |     3 |
+--------+------------+--------+-------+
```

**Now we want the ranking in such a way that each same department has its own ranking based on salary sorting**

```sql
SELECT name, department, salary , DENSE_RANK() OVER(PARTITION BY department ORDER BY salary) AS dRank FROM employees ORDER BY department;
```

```
+--------+------------+--------+-------+
| name   | department | salary | dRank |
+--------+------------+--------+-------+
| Sneha  | Finance    |  55000 |     1 |
| Vikas  | Finance    |  65000 |     2 |
| Anjali | Finance    |  75000 |     3 |
| Priya  | HR         |  40000 |     1 |
| Neha   | HR         |  45000 |     2 |
| Pooja  | HR         |  50000 |     3 |
| Rahul  | IT         |  50000 |     1 |
| Amit   | IT         |  60000 |     2 |
| Raj    | IT         |  70000 |     3 |
| Karan  | IT         |  80000 |     4 |
+--------+------------+--------+-------+
```

**Similarly we want avg salary of each department**

```sql
SELECT name, department, salary , AVG(salary) OVER (PARTITION BY department) AS avg_sal_dep FROM employees ORDER BY department;
```

```
+--------+------------+--------+-------------+
| name   | department | salary | avg_sal_dep |
+--------+------------+--------+-------------+
| Sneha  | Finance    |  55000 |  65000.0000 |
| Vikas  | Finance    |  65000 |  65000.0000 |
| Anjali | Finance    |  75000 |  65000.0000 |
| Priya  | HR         |  40000 |  45000.0000 |
| Neha   | HR         |  45000 |  45000.0000 |
| Pooja  | HR         |  50000 |  45000.0000 |
| Rahul  | IT         |  50000 |  65000.0000 |
| Amit   | IT         |  60000 |  65000.0000 |
| Raj    | IT         |  70000 |  65000.0000 |
| Karan  | IT         |  80000 |  65000.0000 |
+--------+------------+--------+-------------+
```

<br>

### OVER()

`OVER()` tells MySQL that you want to perform a calculation using a window of rows, without combining those rows into one result.

<br>

### LENGTH()

```sql
SELECT name, LENGTH(name) AS name_length FROM users;
```

<br>

### LOWER() and UPPER()

Convert names to lowercase or uppercase:

```sql
SELECT name,
LOWER(name) AS lowercase_name
FROM users;

SELECT name,
UPPER(name) AS uppercase_name
FROM users;
```

<br>

### SUBSTRING
It return the cut string, we can also use negative value
```sql
SELECT SUBSTRING(<column_name>,starting_point,length); eg SELECT SUBSTRING(title, 1, 10) AS 'short title' FROM books;
```

<br>

### REPLACE (str,from_str,to_str) --- This function is case sensitive

```sql
SELECT REPLACE(title, 'e ', '3') FROM books;
```

<br>

### CONCAT()

```sql
SELECT CONCAT(name, ' <', email, '>')
AS user_contact
FROM users;
```

<br>

### NOW()

Current date and time:

```sql
SELECT NOW();
```

<br>

### YEAR(), MONTH(), DAY()

Extract parts of date\_of\_birth:

```sql
SELECT name,
YEAR(date_of_birth) AS birth_year
FROM users;
```

<br>

### DATEDIFF()

Find number of days between today and birthdate:

```sql
SELECT name,
DATEDIFF(CURDATE(), date_of_birth)
AS days_lived
FROM users;
```

<br>

### TIMESTAMPDIFF()

Calculate age in years:

```sql
SELECT name,
TIMESTAMPDIFF(YEAR, date_of_birth, CURDATE())
AS age
FROM users;
```

<br>

### ROUND(), FLOOR(), CEIL()

```sql
SELECT salary,
ROUND(salary) AS rounded,
FLOOR(salary) AS floored,
CEIL(salary) AS ceiled
FROM users;
```

<br>

### MOD()

Find even or odd user IDs:

```sql
SELECT id,
MOD(id, 2) AS remainder
FROM users;
```

<br>

### IF()

```sql
SELECT name,
gender,
IF(gender = 'Female', 'Yes', 'No')
AS is_female
FROM users;
```

<br>

> ### MySQL Transactions and AutoCommit

In MySQL, **Transactions** allow you to execute multiple SQL queries as a single logical unit of work. Either all queries succeed, or none of them are committed.

For example, consider a bank transfer:

- User A transfers ₹1,000 to User B.
- We need to deduct ₹1,000 from User A's account.
- We need to add ₹1,000 to User B's account.

Both operations must succeed. Imagine the deduction succeeds but adding money to User B fails. This would create inconsistent data.

We solve this using transactions.

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 1000
WHERE user_id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE user_id = 2;

COMMIT;
```

Here:

- `START TRANSACTION`: Begins a transaction.
- `COMMIT`: Permanently saves all changes.
- `ROLLBACK`: Reverts all changes made in the current transaction.

If something goes wrong:

```sql
START TRANSACTION;

UPDATE accounts
SET balance = balance - 1000
WHERE user_id = 1;

-- Something went wrong here

ROLLBACK;
```

The deduction will also be reverted.

<br>

> ### What is AutoCommit in MySQL?

AutoCommit determines whether MySQL automatically commits each SQL statement after successful execution.

By default, MySQL has:

```
autocommit = 1;
```

This means AutoCommit is enabled.


**What happens when AutoCommit is disabled?**

```sql
SET autocommit = 0;

UPDATE users
SET name = 'John'
WHERE id = 1;
```

Now, the changes are not automatically committed.

You need to explicitly execute:

```sql
COMMIT;
```

Or discard the changes using:

```sql
ROLLBACK;
```

<br>

> ### How to use Transactions in Node.js (MySQL)

Since you're working with Node.js and MySQL, let's understand how this works in a real backend.

Using the `mysql2` package:

```js
const connection = await pool.getConnection();

try {
    await connection.beginTransaction();

    await connection.execute(
        `UPDATE accounts
         SET balance = balance - ?
         WHERE user_id = ?`,
        [1000, 1]
    );

    await connection.execute(
        `UPDATE accounts
         SET balance = balance + ?
         WHERE user_id = ?`,
        [1000, 2]
    );

    await connection.commit();

    console.log("Transaction successful");

} catch (error) {
    await connection.rollback();

    console.error("Transaction failed:", error);

} finally {
    connection.release();
}
```

**Important interview point:** Always execute all queries belonging to a transaction using the same database connection.

Why?

Because transactions are connection-specific. If you execute the first query on connection A and the second query on connection B, they won't belong to the same transaction.

Also, in production, you should ensure rollback errors are handled and that you validate affected rows (for example, checking whether User A actually had sufficient balance).

<br>

> ### Understanding PRIMARY KEY in MySQL

A PRIMARY KEY is a constraint in SQL that uniquely identifies each row in a table. It is one of the most important concepts in database design.

- Must be unique
- Cannot be NULL
- Is used to identify rows in a table
- Can be a single column or a combination of columns
- Each table can have only one primary key

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);
```
<br>

> ### How Is PRIMARY KEY Different from UNIQUE?

At first glance, PRIMARY KEY and UNIQUE might seem similar since both prevent duplicate values. But there are important differences:

| Feature | PRIMARY KEY | UNIQUE |
| --- | --- | --- |
| Must be unique | Yes | Yes |
| Allows NULL values | No | Yes (one or more NULLs allowed) |
| How many allowed | Only one per table | Can have multiple |
| Required by table | Recommended, often required | Optional |
| Dropping | Cannot be easily dropped | Can be dropped anytime |

<br>

> ### Dropping Keys

#### Can I Drop a PRIMARY KEY?

Yes, but it is more restricted than dropping a UNIQUE constraint.

```sql
ALTER TABLE users
DROP PRIMARY KEY;
```

This may fail if the primary key is being used elsewhere (like in a foreign key or auto\_increment column).

To drop a UNIQUE constraint:

```sql
ALTER TABLE users
DROP INDEX email;
```
<br>

> ### Auto Increment and Takeaways

In MySQL, a PRIMARY KEY is often used with the AUTO\_INCREMENT attribute to automatically generate unique values for new rows.

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100)
);
```

This means that every time you insert a new row, MySQL will automatically assign a unique value to the id column.

```sql
ALTER TABLE users
AUTO_INCREMENT = 1000;
```

<br>

> ### Foreign Keys in MySQL

A foreign key is a column that creates a link between two tables. It ensures that the value in one table must match a value in another table.

**Imagine this scenario**: You have a users table. Now you want to store each userʼs address. Instead of putting address columns inside the users table, you create a separate addresses table, and link it to users using a foreign key.

<br>

> ### Creating a Table with a Foreign Key

Letʼs create an addresses table where each address belongs to a user.

```sql
CREATE TABLE addresses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    street VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    pincode VARCHAR(10),
    FOREIGN KEY (user_id)
    REFERENCES users(id)
);
```

<br>

> ### Managing Foreign Keys
- user\_id is a foreign key.
- It references the id column in the users table.
- This ensures that every address must be linked to a valid user.

<br>

> ### Dropping a Foreign Key

To drop a foreign key, you need to know its constraint name. MySQL auto-generates it if you donʼt specify one, or you can name it yourself.

```sql
CREATE TABLE addresses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    CONSTRAINT fk_user
    FOREIGN KEY (user_id)
    REFERENCES users(id)
);
```

To drop it:

```sql
ALTER TABLE addresses
DROP FOREIGN KEY fk_user;
```

<br>

> ### Adding a Foreign Key Later (Using ALTER)

Suppose the foreign key was not defined during table creation. You can add it later using ALTER TABLE:

```sql
ALTER TABLE addresses
ADD CONSTRAINT fk_user
FOREIGN KEY (user_id)
REFERENCES users(id);
```

<br>

> ### Adding ON DELETE Action

By default, if you delete a user that has related addresses, MySQL will throw an error. You can control this behavior with ON DELETE.

```sql
Example with ON DELETE CASCADE:
```

If you want addresses to be automatically deleted when the user is deleted:

```sql
CREATE TABLE addresses (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    street VARCHAR(255),
    city VARCHAR(100),
    state VARCHAR(100),
    pincode VARCHAR(10),
    CONSTRAINT fk_user
    FOREIGN KEY (user_id)
    REFERENCES users(id)
    ON DELETE CASCADE
);
```

<br>

> ### Other ON DELETE Options

| ON DELETE Option | Behavior |
| --- | --- |
| CASCADE | Deletes all related rows in child table |
| SET NULL | Sets the foreign key to NULL in the child table |
| RESTRICT | Prevents deletion of parent if child exists (default) |

<br>

> ### SQL JOINs in MySQL

In SQL, JOINs are used to combine rows from two or more tables based on related columns. Usually a foreign key in one table references a primary key in another.

Weʼll use the following two tables:

#### users table

| id | name |
| --- | --- |
| 1 | Aarav |
| 2 | Sneha |
| 3 | Raj |

#### addresses table

| id | user\_id | city |
| --- | --- | --- |
| 1 | 1 | Mumbai |
| 2 | 2 | Kolkata |
| 3 | 4 | Delhi |

Note: user\_id is a foreign key that references users.id.

<br>

### 1. INNER JOIN

Returns only the matching rows from both tables.

```sql
SELECT users.name, addresses.city
FROM users
INNER JOIN addresses
ON users.id = addresses.user_id;
```

```sql
-- syntex of Inner join
SELECT *
FROM Table1
INNER JOIN Table2
ON ForeignKey = Primarykey
```

<br>

#### Output:

| name | city |
| --- | --- |
| Aarav | Mumbai |
| Sneha | Kolkata |

Raj is excluded because there is no matching address. Delhi is excluded because its user\_id (4) is not in users.

<br>

### 2. LEFT JOIN

Returns all rows from the left table (users), and matching rows from the right table (addresses). If no match is found, NULLs are returned.

```sql
SELECT users.name, addresses.city
FROM users
LEFT JOIN addresses
ON users.id = addresses.user_id;
```

#### Output:

| name | city |
| --- | --- |
| Aarav | Mumbai |
| Sneha | Kolkata |
| Raj | NULL |

Raj is shown even though he doesnʼt have an address.

<br>

### 3. RIGHT JOIN

Returns all rows from the right table (addresses), and matching rows from the left table (users). If no match is found, NULLs are returned.

```sql
SELECT users.name, addresses.city
FROM users
RIGHT JOIN addresses
ON users.id = addresses.user_id;
```

#### Output:

| name | city |
| --- | --- |
| Aarav | Mumbai |
| Sneha | Kolkata |
| NULL | Delhi |

Delhi is shown even though it points to a user\_id that doesnʼt exist.

<br>

### Self join

```sql
SELECT *
FROM Weather w1
JOIN Weather w2
ON w1.id = w2.locationId
```

<br>

> ### SQL UNION and UNION ALL

The UNION operator in SQL is used to combine the result sets of two or more SELECT statements. It removes duplicates by default.

If you want to include all rows including duplicates, use `UNION ALL`.

<br>

#### Example Scenario

You already have a users table for active users. Now, weʼll create an admin\_users table to store users who are administrators or have special roles.

We will then combine the names from both tables using UNION.

#### Step 1: Create the admin_users Table

```sql
CREATE TABLE admin_users (
    id INT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    gender ENUM('Male', 'Female', 'Other'),
    date_of_birth DATE,
    salary INT
);
```

<br>

#### Step 2: Insert Sample Data into admin_users

```sql
INSERT INTO admin_users
(id, name, email, gender, date_of_birth, salary)
VALUES
(101, 'Anil Kumar', 'anil@example.com', 'Male', '1985-04-12', 60000),
(102, 'Pooja Sharma', 'pooja@example.com', 'Female', '1992-09-20', 58000),
(103, 'Rakesh Yadav', 'rakesh@example.com', 'Male', '1989-11-05', 54000),
(104, 'Fatima Begum', 'fatima@example.com', 'Female', '1990-06-30', 62000);
```

<br>

#### Step 3: Use UNION to Combine Data

Letʼs combine the active and admin user names.

```sql
SELECT name FROM users
UNION
SELECT name FROM admin_users;
```

This returns a single list of unique names from both tables.

<br>

> ### UNION ALL Example

If you want to keep duplicate names (if any), use UNION ALL.

```sql
SELECT name FROM users
UNION ALL
SELECT name FROM admin_users;
```

<br>

### Using More Than One Column

```sql
SELECT name, salary FROM users
UNION
SELECT name, salary FROM admin_users;
```

<br>

### Adding Separate Roles

```sql
SELECT name,
'User' AS role
FROM users
UNION
SELECT name,
'Admin' AS role
FROM admin_users;
```

<br>

### Using Order By with UNION

```sql
SELECT name FROM users
UNION
SELECT name FROM admin_users
ORDER BY name;
```

<br>

### Rules of UNION

1. The number of columns and their data types must match in all SELECT statements.
2. UNION removes duplicates by default.
3. UNION ALL keeps duplicates.

<br>

> ### MySQL Views

A view in MySQL is a virtual table based on the result of a SELECT query. It does not store data itself. It always reflects the current data in the base tables.

Views are useful when:

- You want to simplify complex queries
- You want to reuse logic
- You want to hide certain columns from users
- You want a “live snapshot” of filtered data


### Creating a View

Suppose we want a view that lists all users earning more than ₹ 70,000.

```sql
CREATE VIEW high_salary_users AS
SELECT id, name, salary
FROM users
WHERE salary > 70000;
```

#### Querying the View

```sql
SELECT * FROM high_salary_users;
```

This will return all users from the users table where salary is above ₹ 70,000.

<br>

### How Views Stay Updated

#### Step 1: View before update

```sql
SELECT * FROM high_salary_users;
```

Output:

| id | name | salary |
| --- | --- | --- |
| 2 | Sneha | 75000 |
| 5 | Fatima | 80000 |

#### Step 2: Update a userʼs salary

```sql
UPDATE users
SET salary = 72000
WHERE name = 'Raj';
```

*Views Automatically Reflect Changes*

#### Step 3: Query the view again

```sql
SELECT * FROM high_salary_users;
```

New Output:

| id | name | salary |
| --- | --- | --- |
| 2 | Sneha | 75000 |
| 5 | Fatima | 80000 |
| 3 | Raj | 72000 |

Notice how Raj is now included in the view. The view did not need to be updated. Thatʼs because views always reflect live data from the original table.

<br>

### Dropping a View

```sql
DROP VIEW high_salary_users;
```

<br>

> ### MySQL Indexes

Indexes in MySQL are used to speed up data retrieval. They work like the index of a book, helping the database engine find rows faster, especially for searches, filters, and joins.

1. PRIMARY KEY automatically creates an index
2. UNIQUE automatically creates an index
3. FOREIGN KEY can automatically create an index

#### Viewing Indexes on a Table

To see the indexes on a table, use:

```sql
SHOW INDEXES FROM users;
```

This shows all the indexes currently defined on the users table, including the automatically created primary key index.


#### Creating a Single-Column Index

Suppose you're frequently searching users by their email. You can speed this up by indexing the email column.

```sql
CREATE INDEX idx_email ON users(email);
```

#### What this does:

- Creates an index named idx\_email
- Improves performance of queries like:

```sql
SELECT * FROM users WHERE email = 'example@example.com';
```

<br>

### Working with Multi-Column Indexes

- Indexes consume extra disk space
- Indexes slow down INSERT, UPDATE, and DELETE operations slightly
- Use indexes only when needed (for columns used in WHERE, JOIN, and ORDER BY)

<br>

### Creating a Multi-Column Index

If you often query users using both gender and salary, a multi-column index is more efficient than separate indexes.

```sql
CREATE INDEX idx_gender_salary ON users(gender, salary);
```

#### Usage Example:

```sql
SELECT * FROM users
WHERE gender = 'Female' AND salary > 70000;
```

This query can take advantage of the combined index on gender and salary.


#### Index Order Matters

For a multi-column index on (gender, salary):

- This works efficiently:

```sql
WHERE gender = 'Female' AND salary > 70000
```

- But this may not use the index effectively:

```sql
WHERE salary > 70000
```

Because the first column in the index (gender) is missing in the filter.

<br>

#### Dropping an Index

To delete an index:

```sql
DROP INDEX idx_email ON users;
```

<br>

> ### Subqueries in MySQL

A subquery is a query nested inside another query. Subqueries are useful for breaking down complex problems into smaller parts.

They can be used in:

- SELECT statements
- WHERE clauses
- FROM clauses


```sql
SELECT id, name, salary
FROM users
WHERE salary > (
    SELECT AVG(salary) FROM users
);
```

<br>

### Subquery with IN

Now letʼs say we want to find users who have been referred by someone who earns more than ₹ 75,000.

```sql
SELECT id, name, referred_by_id
FROM users
WHERE referred_by_id IN (
    SELECT id FROM users WHERE salary > 75000
);
```

<br>

### GROUP BY and HAVING in MySQL

The GROUP BY clause is used to group rows that have the same values in specified columns. It is typically used with aggregate functions like COUNT, SUM, AVG, MIN, or MAX.

The HAVING clause is used to filter groups after aggregation. It is similar to how WHERE filters individual rows.

#### Example Table: users

Assume this is your users table:

| id | name | gender | salary | referred\_by\_id |
| --- | --- | --- | --- | --- |
| 1 | Aarav | Male | 80000 | NULL |
| 2 | Sneha | Female | 75000 | 1 |
| 3 | Raj | Male | 72000 | 1 |
| 4 | Fatima | Female | 85000 | 2 |
| 5 | Priya | Female | 70000 | NULL |

#### GROUP BY Example: Average Salary by Gender

```sql
SELECT gender, AVG(salary) AS average_salary
FROM users
GROUP BY gender;
```


#### WHERE in GROUP BY - It is added before group

Find how many users were referred by each user:

```sql
SELECT referred_by_id, COUNT(*) AS total_referred
FROM users
WHERE referred_by_id IS NOT NULL
GROUP BY referred_by_id;
```


#### HAVING Clause: Filtering Groups - It is added after group

Letʼs say we only want to show genders where the average salary is greater than ₹ 75,000.

```sql
SELECT gender, AVG(salary) AS avg_salary
FROM users
GROUP BY gender
HAVING AVG(salary) > 75000;
```

#### Why not WHERE?

- WHERE is used before grouping.

- HAVING is used after groups are formed. It is the only way to filter aggregated values.


#### Another Example: Groups with More Than 1 Referral

```sql
SELECT referred_by_id, COUNT(*) AS total_referred
FROM users
WHERE referred_by_id IS NOT NULL
GROUP BY referred_by_id
HAVING COUNT(*) > 1;
```

#### Important Summary

| Clause | Purpose | Can use aggregates? |
| --- | --- | --- |
| WHERE | Filters rows before grouping | No |
| GROUP BY | Groups rows based on column values | N/A |
| HAVING | Filters groups after aggregation | Yes |

Use GROUP BY to organize data, and HAVING to filter those groups based on aggregate conditions.

<br>

### ROLLUP

To get subtotals and grand totals, you can use ROLLUP:

```sql
SELECT gender, COUNT(*) AS total_users
FROM users
GROUP BY gender WITH ROLLUP;
```

This gives you a count of users by gender, along with a grand total for all users.

<br>

### Stored Procedures in MySQL

A stored procedure is a saved SQL block that can be executed later. It is useful for encapsulating logic that can be reused multiple times, such as queries, updates, or conditional operations.

### Why Change the Delimiter?

By default, MySQL uses ;  to end SQL statements.

But when defining stored procedures, we use ;  inside the procedure as well. This can confuse MySQL. To avoid this, we temporarily change the delimiter (e.g. to $$ or //) while creating the procedure.

#### Syntax for Creating a Stored Procedure

```sql
DELIMITER $$
CREATE PROCEDURE procedure_name()
BEGIN
    -- SQL statements go here
END$$
DELIMITER ;
```

After the procedure is created, we reset the delimiter back to ; .

<br>

### Creating a Procedure with Input Parameters

Letʼs say you want to create a stored procedure that inserts a new user into the users table.

#### Example:

```sql
DELIMITER $$
CREATE PROCEDURE AddUser(
    IN p_name VARCHAR(100),
    IN p_email VARCHAR(100),
    IN p_gender ENUM('Male', 'Female', 'Other'),
    IN p_dob DATE,
    IN p_salary INT
)
BEGIN
    INSERT INTO users (name, email, gender, date_of_birth, salary)
    VALUES (p_name, p_email, p_gender, p_dob, p_salary);
END$$
DELIMITER ;
```

This creates a procedure named AddUser that accepts five input parameters.

### Calling the Procedure

You can call the procedure using:

```sql
CALL AddUser('Kiran Sharma', 'kiran@example.com',
'Female', '1994-06-15', 72000);
```

This inserts the new user into the users table.

#### Notes

- Input parameters are declared using the IN keyword.
- Stored procedures are stored in the database and can be reused.

#### Viewing Stored Procedures

```sql
SHOW PROCEDURE STATUS WHERE Db = 'startersql';
```

#### Dropping a Stored Procedure

```sql
DROP PROCEDURE IF EXISTS AddUser;
```

### Summary

| Command | Purpose |
| --- | --- |
| DELIMITER $$ | Temporarily change statement delimiter |
| CREATE PROCEDURE | Defines a new stored procedure |
| CALL procedure\_name(...) | Executes a stored procedure |
| DROP PROCEDURE | Removes an existing procedure |


### Triggers in MySQL

A trigger is a special type of stored program that is automatically executed when a specific event occurs in a table, such as INSERT, UPDATE, or DELETE.

Triggers are commonly used for:

- Logging changes
- Enforcing additional business rules
- Automatically updating related data

#### Basic Trigger Structure

```sql
CREATE TRIGGER trigger_name
AFTER INSERT ON table_name
FOR EACH ROW
BEGIN
    -- statements to execute
END;
```

Triggers can be fired:

- BEFORE or AFTER an event
- On INSERT, UPDATE, or DELETE

<br>

### Scenario: Log Every New User Insertion

Suppose we want to log every time a new user is inserted into the users table.

Weʼll create a separate table called user\_log to store log entries.

#### Step 1: Create the Log Table

```sql
CREATE TABLE user_log (
    id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    name VARCHAR(100),
    created_on TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Step 2: Create the Trigger

We now define a trigger that runs after a new user is added.

```sql
DELIMITER $$
CREATE TRIGGER after_user_insert
AFTER INSERT ON users
FOR EACH ROW
BEGIN
    INSERT INTO user_log (user_id, name)
    VALUES (NEW.id, NEW.name);
END$$
DELIMITER ;
```

#### Explanation:

- AFTER INSERT means the trigger fires after the user is inserted.
- NEW refers to the new row being added to the users table.
- We insert the new userʼs ID and name into the user\_log table.


#### Step 3: Test the Trigger

```sql
CALL AddUser('Ritika Jain', 'ritika@example.com',
'Female', '1996-03-12', 74000);
```

Now check the user\_log table:

```sql
SELECT * FROM user_log;
```

You should see Ritikaʼs info automatically logged.

#### Dropping a Trigger

If you need to remove a trigger:

```sql
DROP TRIGGER IF EXISTS after_user_insert;
```

#### Summary

| Trigger Component | Description |
| --- | --- |
| BEFORE / AFTER | When the trigger runs |
| INSERT / UPDATE / DELETE | What kind of action triggers it |
| NEW.column | Refers to the new row (for INSERT, UPDATE) |
| OLD.column | Refers to the old row (for UPDATE, DELETE) |
| FOR EACH ROW | Executes for each affected row |

<br>

### TRUNCATE Keyword

TRUNCATE removes all rows from a table, but keeps the table structure.

```sql
TRUNCATE TABLE users;
```

- Faster than DELETE FROM users
- Cannot be rolled back in most cases

<br>

### CHANGE vs MODIFY Column

Both CHANGE and MODIFY are used to alter existing columns in a table.

#### CHANGE: Rename and change datatype

```sql
ALTER TABLE users
CHANGE COLUMN city location VARCHAR(150);
```

This renames city to location and changes its type.

#### MODIFY: Only change datatype

```sql
ALTER TABLE users
MODIFY COLUMN salary BIGINT;
```

This changes only the datatype of salary.

<br>

### Joining the two table. (many to many) - In this we create a additional table and add foreign key to both table

```sql
CREATE TABLE reviewers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL
);

CREATE TABLE series (
    id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100),
    released_year YEAR,
    genre VARCHAR(100)
);

CREATE TABLE reviews (
    id INT PRIMARY KEY AUTO_INCREMENT,
    rating DECIMAL(2 , 1 ),
    series_id INT,
    reviewer_id INT,
    FOREIGN KEY (series_id)
        REFERENCES series (id),
    FOREIGN KEY (reviewer_id)
        REFERENCES reviewers (id)
);

INSERT INTO series (title, released_year, genre) VALUES
    ('Archer', 2009, 'Animation'),
    ('Arrested Development', 2003, 'Comedy'),
    ("Bob's Burgers", 2011, 'Animation'),
    ('Bojack Horseman', 2014, 'Animation'),
    ("Breaking Bad", 2008, 'Drama'),
    ('Curb Your Enthusiasm', 2000, 'Comedy'),
    ("Fargo", 2014, 'Drama'),
    ('Freaks and Geeks', 1999, 'Comedy'),
    ('General Hospital', 1963, 'Drama'),
    ('Halt and Catch Fire', 2014, 'Drama'),
    ('Malcolm In The Middle', 2000, 'Comedy'),
    ('Pushing Daisies', 2007, 'Comedy'),
    ('Seinfeld', 1989, 'Comedy'),
    ('Stranger Things', 2016, 'Drama');
 
 
INSERT INTO reviewers (first_name, last_name) VALUES
    ('Thomas', 'Stoneman'),
    ('Wyatt', 'Skaggs'),
    ('Kimbra', 'Masters'),
    ('Domingo', 'Cortes'),
    ('Colt', 'Steele'),
    ('Pinkie', 'Petit'),
    ('Marlon', 'Crafford');
    
 
INSERT INTO reviews(series_id, reviewer_id, rating) VALUES
    (1,1,8.0),(1,2,7.5),(1,3,8.5),(1,4,7.7),(1,5,8.9),
    (2,1,8.1),(2,4,6.0),(2,3,8.0),(2,6,8.4),(2,5,9.9),
    (3,1,7.0),(3,6,7.5),(3,4,8.0),(3,3,7.1),(3,5,8.0),
    (4,1,7.5),(4,3,7.8),(4,4,8.3),(4,2,7.6),(4,5,8.5),
    (5,1,9.5),(5,3,9.0),(5,4,9.1),(5,2,9.3),(5,5,9.9),
    (6,2,6.5),(6,3,7.8),(6,4,8.8),(6,2,8.4),(6,5,9.1),
    (7,2,9.1),(7,5,9.7),
    (8,4,8.5),(8,2,7.8),(8,6,8.8),(8,5,9.3),
    (9,2,5.5),(9,3,6.8),(9,4,5.8),(9,6,4.3),(9,5,4.5),
    (10,5,9.9),
    (13,3,8.0),(13,4,7.2),
    (14,2,8.5),(14,3,8.9),(14,4,8.9);
```

<br>

### Window function - window functions perform aggregate operations on groups of rows, but they produce a result FOR EACH ROW.
basically jab hum group by use karte h tab no of rows reduced ho jati h aut tab value milti h but windows wale case me value milti h but bina rows reduce hue

<br>

### over clasue - The OVER() clause constructs a window. When it's empty, the window will include all records

```sql
SELECT 
    emp_no, department, salary, MIN(salary), MAX(salary)
FROM
    employees;

-- below one do not reduce the column count
SELECT 
    emp_no, 
    department, 
    salary, 
    MIN(salary) OVER(),
    MAX(salary) OVER()
FROM employees;
```

<br>

### over(Partition by department) clasue - the concept remain same that row don't get reduced but the row having same name comes side by side

```sql
SELECT 
    emp_no, 
    department, 
    salary, 
    AVG(salary) OVER(PARTITION BY department) AS dept_avg,
    AVG(salary) OVER() AS company_avg
FROM employees;

-- over(Partition by department Order by ) clasue - within department, it sorted the row
SELECT 
    emp_no, 
    department, 
    salary, 
    SUM(salary) OVER(PARTITION BY department ORDER BY salary) AS rolling_dept_salary,
    SUM(salary) OVER(PARTITION BY department) AS total_dept_salary
FROM employees;

-- We have the rank() and row_number() in the over. row number count the number of rows. dense rank gives rank within rank
SELECT 
    emp_no, 
    department, 
    salary,
    ROW_NUMBER() OVER(PARTITION BY department ORDER BY salary DESC) as dept_row_number,
    RANK() OVER(PARTITION BY department ORDER BY salary DESC) as dept_salary_rank,
    RANK() OVER(ORDER BY salary DESC) as overall_rank,
    DENSE_RANK() OVER(ORDER BY salary DESC) as overall_dense_rank,
    ROW_NUMBER() OVER(ORDER BY salary DESC) as overall_num
FROM employees ORDER BY overall_rank;



-- NTILE in Over -  Divide a partition into N groups
SELECT 
    emp_no, 
    department, 
    salary,
    NTILE(4) OVER(PARTITION BY department ORDER BY salary DESC) AS dept_salary_quartile,
	NTILE(4) OVER(ORDER BY salary DESC) AS salary_quartile
FROM employees;

-- First Value
SELECT 
    emp_no, 
    department, 
    salary,
    FIRST_VALUE(emp_no) OVER(PARTITION BY department ORDER BY salary DESC) as highest_paid_dept,
    FIRST_VALUE(emp_no) OVER(ORDER BY salary DESC) as highest_paid_overall
FROM employees;

-- LAG in values - LAG gives the previous or last value of row, LEAD gives the next value
SELECT 
    emp_no, 
    department, 
    salary,
    salary - LAG(salary) OVER(ORDER BY salary DESC) as salary_diff
FROM employees;
```

### Keep in mind CONSTRAINT is basically add on validation. means existing plus this one

<br>

> ### Top 10 MySQL query interview questions

```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    salary INT,
    department_id INT,
    manager_id INT
);


INSERT INTO employees (id, name, salary, department_id, manager_id) VALUES
(1, 'John', 110000, 1, NULL),
(2, 'Alice', 90000, 1, 1),
(3, 'Bob', 80000, 1, 1),
(4, 'Charlie', 80000, 1, 1),
(5, 'David', 70000, 1, 1),
(6, 'Emma', 90000, 2, NULL),
(7, 'Frank', 75000, 2, 6),
(8, 'Grace', 60000, 2, 6),
(9, 'Henry', 110000, 3, NULL),
(10, 'Ivy', 95000, 3, 9),
(11, 'Jack', 85000, 3, 9),
(12, 'Kate', 70000, 3, 9),
(13, 'Peter', 120000, 1, 1);

SELECT * FROM employees;
```

<br>

### 1. Find the second-highest salary from employees or Nth highest

```sql
SELECT MAX(salary) FROM employees WHERE salary < (SELECT MAX(salary) FROM employees)
```

```sql
SELECT DISTINCT salary FROM employees ORDER BY salary DESC LIMIT 1 OFFSET 1;
```

```sql
SELECT salary
FROM ( SELECT salary,DENSE_RANK() OVER (ORDER BY salary DESC) AS ranking FROM employees ) AS ranked_employees
WHERE ranking = 3;
```

Find the third-highest salary without using LIMIT

```sql
SELECT MAX(salary) AS third_highest_salary
FROM employees
WHERE salary < (
    SELECT MAX(salary)
    FROM employees
    WHERE salary < (
        SELECT MAX(salary)
        FROM employees
    )
);
```

<br>

### 2. Find duplicate records in a table from employees

```sql
SELECT salary, COUNT(*) AS total FROM employees GROUP BY salary HAVING COUNT(*) > 1;
```

<br>

### 3. Find employees earning more than their manager from employee

```sql
SELECT
    e.name AS employee_name,
    e.salary AS employee_salary,
    m.name AS manager_name,
    m.salary AS manager_salary
FROM employees e
INNER JOIN employees m
    ON e.manager_id = m.id
WHERE e.salary > m.salary;
```

**Hint:** Use the self join

<br>

### 4. Find the highest-paid employee in each department from employees and 2nd highest

```sql
SELECT *
FROM (
    SELECT *, DENSE_RANK() OVER ( PARTITION BY department_id ORDER BY salary DESC ) AS salary_rank
    FROM employees
) AS ranked
WHERE salary_rank = 1;
```

Find the top 3 highest-paid employees in each department

```sql
SELECT *
FROM (
    SELECT
        e.*,
        DENSE_RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS ranking
    FROM employees e
) AS ranked
WHERE ranking <= 3;
```

<br>

### 5. Find employees whose salary is greater than the department's average salary

```sql
SELECT * FROM employees WHERE salary > (SELECT AVG(salary) FROM employees);
```

<br>

### 6. Find employees whose salary is greater than the each department's average salary

```sql
SELECT *
FROM (
    SELECT
        *,
        AVG(salary) OVER (
            PARTITION BY department_id
        ) AS department_avg_salary
    FROM employees
) AS emp
WHERE salary > department_avg_salary;
```

<br>

### 7. Find departments having more than 5 employees

```sql
SELECT
    department_id,
    COUNT(*) AS employee_count
FROM employees
GROUP BY department_id
HAVING COUNT(*) > 5;
```

If you also want the department name:

```sql
SELECT
    d.department_name,
    COUNT(e.id) AS employee_count
FROM departments d
INNER JOIN employees e
    ON d.id = e.department_id
GROUP BY d.id, d.department_name
HAVING COUNT(e.id) > 5;
```

<br>

### 8. Find employees who have the same salary

```sql
SELECT *
FROM employees
WHERE salary IN (
    SELECT salary
    FROM employees
    GROUP BY salary
    HAVING COUNT(*) > 1
)
ORDER BY salary;
```

```sql
SELECT a.name, a.id, a.salary,b.name,b.id FROM employees a 
JOIN employees b
ON a.salary = b.salary 
WHERE a.id < b.id
```

<br>

### How to JOIN 3 tables

```sql
SELECT
    u.id,
    u.name,
    o.id AS order_id,
    p.product_name
FROM users u
INNER JOIN orders o
    ON u.id = o.user_id
INNER JOIN products p
    ON o.product_id = p.id;
```

<br>
<br>

--------------- POSTGRESQL----------------

- PostgreSQL – Database engine.
- pgAdmin – GUI for managing PostgreSQL.
- DBeaver – Alternative database management tool.

> ### Connect to Server

1. Connect using pgAdmin (GUI)

Follow these steps:
1. Open pgAdmin.
2. Right-click on Servers.
3. Select Register → Server.
4. Under General, enter a server name, for example My PostgreSQL Server.
5. Under Connection, enter details and save

<br>

2. Connect to PostgreSQL from Node.js

```
npm install pg
```

db.js
```js
const { Pool } = require('pg');

const pool = new Pool({
    user: 'postgres',
    host: 'localhost',
    database: 'my_database',
    password: 'your_password',
    port: 5432
});

module.exports = pool;
```

```js
const express = require('express');
const pool = require('./db');

const app = express();

app.get('/users', async (req, res) => {
    try {
        const result = await pool.query('SELECT * FROM users');

        res.json(result.rows);
    } catch (error) {
        console.error(error);
        res.status(500).json({ message: 'Database error' });
    }
});

app.listen(3000);
```

<br>
<br>

> ### Syntax differences between mySQL and PostgreSQL


### 1. Creating a table

**MySQL**

```sql
CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150),
    age INT
);
```

**PostgreSQL**

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(150),
    age INT
);
```

Main differences:

| MySQL          | PostgreSQL   |
| -------------- | ------------ |
| AUTO_INCREMENT | SERIAL       |

<br>


### 2. Returning inserted records

This is an important difference.

**MySQL**

```sql
INSERT INTO users (name, email, age)
VALUES ('John', 'john@gmail.com', 28);

SELECT LAST_INSERT_ID();
```

**PostgreSQL**

```sql
INSERT INTO users (name, email, age)
VALUES ('John', 'john@gmail.com', 28)
RETURNING id;
```

PostgreSQL's `RETURNING` is particularly useful because it can return the inserted or updated row directly.

For example:

```sql
UPDATE users
SET age = 30
WHERE id = 1
RETURNING *;
```

You can use `RETURNING` with INSERT, UPDATE, and DELETE.

<br>


### 3. UNIQUE constraint

Both support the same basic syntax.

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(150) UNIQUE
);
```

However, there is an important NULL difference in how uniqueness is handled.

- MySQL permits multiple NULL values in a UNIQUE column.
- PostgreSQL also permits multiple NULL values by default.
- PostgreSQL additionally supports `NULLS NOT DISTINCT`, which treats NULL values as equal for uniqueness.

Example:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    email VARCHAR(150) UNIQUE NULLS NOT DISTINCT
);
```

This is a PostgreSQL-specific option.

# **3. JOINs comparison**

## **3.4 FULL OUTER JOIN**

Returns all matching and non-matching records from both tables.

```sql
SELECT
    users.name,
    orders.amount
FROM users
FULL OUTER JOIN orders
    ON users.id = orders.user_id;
```

PostgreSQL supports FULL OUTER JOIN

MySQL does not directly support FULL OUTER JOIN

In MySQL, you can achieve similar results using LEFT JOIN and RIGHT JOIN with UNION.

```sql
SELECT
    users.name,
    orders.amount
FROM users
LEFT JOIN orders
    ON users.id = orders.user_id

UNION

SELECT
    users.name,
    orders.amount
FROM users
RIGHT JOIN orders
    ON users.id = orders.user_id;
```

## **3.5 CROSS JOIN**

Returns the Cartesian product of both tables.

```sql
SELECT *
FROM users
CROSS JOIN orders;
```

If the first table contains 3 records and the second contains 3 records, the result contains 9 combinations.

Same syntax in both.


### **What is LATERAL JOIN?**

This is an interesting PostgreSQL feature.

Normally, a subquery in the FROM clause cannot directly reference columns from a preceding table in that same FROM clause.

`LATERAL` allows that.

Example:

```sql
SELECT
    u.id,
    u.name,
    recent_order.amount
FROM users u
LEFT JOIN LATERAL (
    SELECT amount
    FROM orders o
    WHERE o.user_id = u.id
    ORDER BY o.id DESC
    LIMIT 1
) recent_order ON TRUE;
```

What happens here?

1. PostgreSQL takes one user.
2. It executes the subquery using that user's ID.
3. It fetches the latest matching order.
4. It repeats this for the remaining users.

This is useful when you need to fetch the latest order, latest payment, or latest transaction for every customer.

MySQL 8.0.14+ also supports lateral derived tables, so this is no longer an exclusive PostgreSQL feature.

# **4. GROUP BY and HAVING comparison**


## **4.4 String aggregation**

Suppose you want to retrieve all product names for each category in a single row.

**MySQL**

```sql
SELECT
    category_id,
    GROUP_CONCAT(name) AS products
FROM products
GROUP BY category_id;
```

**PostgreSQL**

```sql
SELECT
    category_id,
    STRING_AGG(name, ', ') AS products
FROM products
GROUP BY category_id;
```

Result:

| category_id | products               |
| ----------- | ---------------------- |
| 1           | Mobile, Laptop, Tablet |
| 2           | Shirt, Jeans           |


## **5.6 Correlated subquery**

A correlated subquery references a column from the outer query.

Example: Find products whose price is greater than the average price of their own category.

```sql
SELECT *
FROM products p
WHERE price > (
    SELECT AVG(price)
    FROM products
    WHERE category_id = p.category_id
);
```

The inner query depends on the current product's category.

Both databases support this.




## **6.2 Decimal and floating-point types**

| MySQL        | PostgreSQL                |
| ------------ | ------------------------- |
| DECIMAL(p,s) | NUMERIC(p,s)              |
| NUMERIC(p,s) | NUMERIC(p,s)              |
| FLOAT        | REAL / FLOAT4             |
| DOUBLE       | DOUBLE PRECISION / FLOAT8 |

For money-related values, prefer exact numeric types.

```sql
CREATE TABLE products (
    price NUMERIC(10,2)
);
```

Both databases support this syntax.

For example, `NUMERIC(10,2)` allows 10 total digits, with 2 digits after the decimal point.

## **6.3 String types**

| MySQL      | PostgreSQL |
| ---------- | ---------- |
| CHAR(n)    | CHAR(n)    |
| VARCHAR(n) | VARCHAR(n) |
| TEXT       | TEXT       |
| TINYTEXT   | TEXT       |
| MEDIUMTEXT | TEXT       |
| LONGTEXT   | TEXT       |

Example:

```sql
CREATE TABLE users (
    name VARCHAR(100),
    description TEXT
);
```

Same syntax.

PostgreSQL's `TEXT` can store variable-length text without a fixed declared maximum (subject to PostgreSQL's overall field-size limit).

## **6.4 Boolean type**

**MySQL**

```sql
CREATE TABLE users (
    is_active BOOLEAN
);
```

In MySQL, `BOOLEAN` is an alias for `TINYINT(1)`.

**PostgreSQL**

```sql
CREATE TABLE users (
    is_active BOOLEAN
);
```

PostgreSQL has a genuine Boolean type.

Values:

```sql
-- PostgreSQL
INSERT INTO users (is_active)
VALUES (TRUE);
```

PostgreSQL supports:

- TRUE
- FALSE
- NULL

In MySQL, Boolean values are represented internally as numeric values.

## **6.5 Date and time types**

| MySQL     | PostgreSQL                                        |
| --------- | ------------------------------------------------- |
| DATE      | DATE                                              |
| TIME      | TIME                                              |
| DATETIME  | TIMESTAMP WITHOUT TIME ZONE                       |
| TIMESTAMP | TIMESTAMP WITH TIME ZONE (conceptually different) |
| YEAR      | No direct equivalent                              |

Example:

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY,
    order_date DATE,
    created_at TIMESTAMP
);
```

Both support the common DATE and TIMESTAMP syntax.

But be careful with timezone handling.

PostgreSQL:

```sql
created_at TIMESTAMP WITH TIME ZONE
```

Also called `TIMESTAMPTZ`.

It represents an absolute point in time and converts displayed values according to the session timezone.

MySQL's `TIMESTAMP` also performs timezone conversion, but its storage and supported range differ. MySQL `DATETIME` does not perform automatic timezone conversion.

## **6.6 JSON types**

This is a particularly important difference for backend developers.

**MySQL**

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    details JSON
);
```

**PostgreSQL**

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    details JSON
);
```

PostgreSQL supports two JSON types:

- `JSON`: Stores JSON text and validates its structure.
- `JSONB`: Stores a decomposed binary representation, which supports efficient indexing and querying.

Example:

```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    details JSONB
);
```

Sample data:

```sql
INSERT INTO users (id, details)
VALUES (
    1,
    '{"city": "Delhi", "age": 28}'
);
```

Retrieve city:

**PostgreSQL**

```sql
SELECT details->>'city'
FROM users;
```

**MySQL**

```sql
SELECT JSON_UNQUOTE(
    JSON_EXTRACT(details, '$.city')
)
FROM users;
```

Notice the syntax difference.

PostgreSQL provides convenient JSON operators:

| Operator | Meaning                                     |
| -------- | ------------------------------------------- |
| `->`     | Get JSON object or array element            |
| `->>`    | Get value as text                           |
| `@>`     | Check JSON containment                      |
| `?`      | Check whether a key or array element exists |

## **6.7 ENUM**

Suppose an order can have only these statuses:

- pending
- completed
- cancelled

**MySQL**

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY,
    status ENUM(
        'pending',
        'completed',
        'cancelled'
    )
);
```

**PostgreSQL**

First create an ENUM type:

```sql
CREATE TYPE order_status AS ENUM (
    'pending',
    'completed',
    'cancelled'
);
```

Then use it:

```sql
CREATE TABLE orders (
    id INT PRIMARY KEY,
    status order_status
);
```

Important difference: PostgreSQL ENUM is a separately defined database type that can be reused across tables.

## **6.8 UUID**

UUID is useful when you want globally unique identifiers rather than sequential integer IDs.

**MySQL**

```sql
CREATE TABLE users (
    id CHAR(36) PRIMARY KEY
);
```

MySQL also supports a native `UUID` data type starting with MySQL 8.4.

**PostgreSQL**

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid()
);
```

PostgreSQL has a native UUID type.


## **7.2 Current date and time**

Both support:

```sql
SELECT CURRENT_DATE;
SELECT CURRENT_TIMESTAMP;
```

## **7.3 Case-insensitive search**

**MySQL**

```sql
SELECT *
FROM users
WHERE name LIKE '%john%';
```

Whether LIKE is case-sensitive depends on the collation.

**PostgreSQL**

```sql
SELECT *
FROM users
WHERE name ILIKE '%john%';
```

`ILIKE` performs case-insensitive pattern matching.

## **7.4 Upsert (INSERT or UPDATE)**

This is very useful in real-world backend development.

Suppose a user already exists, and you want to update their name instead of inserting a duplicate.

**MySQL**

```sql
INSERT INTO users (id, name)
VALUES (1, 'John')
ON DUPLICATE KEY UPDATE
name = 'John';
```

**PostgreSQL**

```sql
INSERT INTO users (id, name)
VALUES (1, 'John')
ON CONFLICT (id)
DO UPDATE SET
name = EXCLUDED.name;
```

`EXCLUDED` refers to the row that was attempted to be inserted.

## **7.5 Auto-generated IDs**

**MySQL**

```sql
id INT AUTO_INCREMENT PRIMARY KEY
```

**PostgreSQL**

```sql
id SERIAL PRIMARY KEY
```

Or the more modern standard:

```sql
id INT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY
```

# **8. Indexes comparison**


**Partial index**

```sql
CREATE INDEX idx_active_users
ON users(email)
WHERE status = 'active';
```

This index contains only active users.

MySQL does not support PostgreSQL-style partial indexes directly.


<br>
<br>

> ### When will you choose MySQL vs PostgreSQL

**1. When would I choose MySQL?**

I would prefer **MySQL when the application primarily deals with traditional relational data and straightforward database operations.**


1. Traditional CRUD-based applications
2. Simple relational queries
3. Existing MySQL infrastructure
4. Read-heavy applications

**Note that PostgreSQL can also handle read-heavy workloads. This isn't an exclusive MySQL advantage.**

<br>

**2. When would I choose PostgreSQL?**

I would prefer **PostgreSQL when the application requires advanced database capabilities, complex queries, or flexible data handling.**

**Condition 1: Complex queries and reporting**

Imagine we're building an analytics platform.

We need to calculate:

- Monthly revenue.
- Customer purchase patterns.
- Top-performing products.

PostgreSQL provides powerful SQL features, including CTEs, window functions, and advanced aggregation.

MySQL supports CTEs and window functions too, but PostgreSQL provides additional capabilities for sophisticated queries.


**Condition 2: Heavy JSON operations**

Imagine we're storing dynamic product configurations.

Different products have different attributes.

For example:

```json
{
  "productId": 101,
  "attributes": {
    "color": "black",
    "storage": "256GB",
    "warranty": "2 years"
  }
}
```

If we frequently need to query, filter, and index these JSON properties, PostgreSQL's JSONB functionality is particularly useful.

**Condition 3: Advanced indexing requirements**

PostgreSQL provides specialized indexes:

- GIN
- GiST
- BRIN
- B-tree
- Hash

These give us more indexing options for specialized workloads.

**Condition 4: Geographical applications**

Imagine we're building an application like Uber.

We need to:

- Find nearby drivers.
- Calculate geographical distances.
- Search locations within a particular radius.
- Perform geographical queries.

PostgreSQL with its PostGIS extension is an excellent choice for these requirements.

**Condition 5: Advanced data integrity and extensibility**

If our application requires custom data types, advanced constraints, extensions, or sophisticated database-level operations, PostgreSQL gives us considerable flexibility.
