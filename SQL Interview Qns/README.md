
# **SQL Interview Questions – Complete Preparation**



Placement preparation

SQL Server



## **Part 1 – SQL Fundamentals**

**1. What is SQL?**

SQL stands for Structured Query Language. It is used to store, retrieve, manipulate, and manage data in relational databases.

Tanglish: Database-la data insert, update, delete, retrieve panna SQL use pannuvom.

**2. What is a Database?**

A database is an organized collection of data that can be easily accessed, managed, and updated.

**3. What is DBMS?**

DBMS stands for Database Management System. It is software used to create, store, manage, and retrieve data.

Examples: MySQL, SQL Server, Oracle.

**4. What is RDBMS?**

RDBMS stands for Relational Database Management System. It stores data in tables and establishes relationships between tables.

**5. What is a Table?**

A table is a collection of related data organized into rows and columns.

**6. What are Rows and Columns?**

- Row: Represents one record.
- Column: Represents one attribute or field.

**7. What is a Primary Key?**

A Primary Key uniquely identifies each record in a table. It cannot contain NULL or duplicate values.

**8. What is a Foreign Key?**

A Foreign Key is a column that references a Primary Key or a unique candidate key in another table to establish a relationship.

**9. What is NULL?**

NULL represents a missing or unknown value. It is different from zero or an empty string.

**10. What is a Schema?**

A schema is a logical container used to organize database objects such as tables, views, and procedures.

Example: `dbo.Employee`

## **Part 2 – SQL Commands**

**11. What are the types of SQL commands?**

| Type | Purpose              | Commands                      |
| ---- | -------------------- | ----------------------------- |
| DDL  | Structure management | CREATE, ALTER, DROP, TRUNCATE |
| DML  | Data modification    | INSERT, UPDATE, DELETE        |
| DQL  | Data retrieval       | SELECT                        |
| DCL  | Access control       | GRANT, REVOKE                 |
| TCL  | Transaction control  | COMMIT, ROLLBACK, SAVEPOINT\* |

\*SQL Server transaction handling has some differences in syntax and behavior.

**12. Difference between DELETE, TRUNCATE and DROP?**

| DELETE                            | TRUNCATE            | DROP                 |
| --------------------------------- | ------------------- | -------------------- |
| Deletes selected rows or all rows | Removes all rows    | Removes entire table |
| WHERE supported                   | WHERE not supported | WHERE not supported  |
| Table remains                     | Table remains       | Table removed        |

**13. What is CREATE?**

CREATE is used to create database objects.

```
CREATE TABLE Student (
    StudentID INT,
    StudentName VARCHAR(50)
);
```

**14. What is ALTER?**

ALTER modifies the structure of an existing table.

```
ALTER TABLE Student
ADD Email VARCHAR(100);
```

**15. What is UPDATE?**

UPDATE modifies existing records.

```
UPDATE Student
SET StudentName = 'Ragavi'
WHERE StudentID = 101;
```

**16. What is INSERT?**

INSERT adds new records into a table.

```
INSERT INTO Student
VALUES (101, 'Ragavi');
```

**17. What is SELECT?**

SELECT retrieves data from a table.

```
SELECT * FROM Student;
```

**18. What is DISTINCT?**

DISTINCT returns unique values and removes duplicates from the result.

```
SELECT DISTINCT Department
FROM Employee;
```

## **Part 3 – Constraints and Keys**

**19. What are Constraints?**

Constraints are rules applied to table columns to maintain data accuracy and integrity.

**20. What are the different types of constraints?**

- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- CHECK
- DEFAULT

**21. Difference between Primary Key and Unique Key?**

| Primary Key                  | Unique Key                                                              |
| ---------------------------- | ----------------------------------------------------------------------- |
| Uniquely identifies each row | Prevents duplicate values                                               |
| Cannot contain NULL          | SQL Server UNIQUE constraints allow a NULL value, subject to uniqueness |
| One per table                | Multiple per table                                                      |

**22. What is a Composite Key?**

A Composite Key is a key created using two or more columns to uniquely identify a record.

**23. What is a Candidate Key?**

A Candidate Key is a minimal column or combination of columns that can uniquely identify each row.

**24. What is an Alternate Key?**

An Alternate Key is a candidate key that is not selected as the Primary Key.

**25. What is CHECK Constraint?**

CHECK ensures that values satisfy a specified condition.

```
Age INT CHECK (Age >= 18)
```

**26. What is DEFAULT Constraint?**

DEFAULT inserts a predefined value when a value is not supplied.

```
City VARCHAR(50) DEFAULT 'Chennai'
```

**27. What is Referential Integrity?**

Referential Integrity ensures that relationships between tables remain valid through foreign key constraints.

## **Part 4 – SQL Operators and Filtering**

**28. What is WHERE?**

WHERE filters records based on a specified condition.

```
SELECT *
FROM Employee
WHERE Salary > 25000;
```

**29. Difference between WHERE and HAVING?**

- WHERE filters individual rows before grouping.
- HAVING filters groups after GROUP BY.

**30. What is BETWEEN?**

BETWEEN selects values within a specified range, including both endpoints.

```
SELECT *
FROM Employee
WHERE Salary BETWEEN 20000 AND 40000;
```

**31. What is IN?**

IN checks whether a value matches any value in a specified list.

```
SELECT *
FROM Employee
WHERE Department IN ('IT', 'HR');
```

**32. What is LIKE?**

LIKE is used for pattern matching.

```
SELECT *
FROM Employee
WHERE EmpName LIKE 'R%';
```

- `%` – Zero or more characters.
- `_` – Exactly one character.

**33. Difference between AND and OR?**

- AND: All conditions must be true.
- OR: At least one condition must be true.

**34. What is ORDER BY?**

ORDER BY sorts query results in ascending or descending order.

```
SELECT *
FROM Employee
ORDER BY Salary DESC;
```

**35. What is IS NULL?**

IS NULL checks whether a column contains NULL values.

```
SELECT *
FROM Employee
WHERE Department IS NULL;
```

## **Part 5 – SQL Joins**

**36. What is a JOIN?**

JOIN combines records from two or more tables using a related column.

**37. What are the types of JOINs?**

1. INNER JOIN
2. LEFT JOIN
3. RIGHT JOIN
4. FULL OUTER JOIN
5. CROSS JOIN
6. SELF JOIN

**38. What is INNER JOIN?**

Returns only matching records from both tables.

```
SELECT S.StudentName, D.DeptName
FROM Student_Key S
INNER JOIN Department_Key D
ON S.DeptID = D.DeptID;
```

**39. What is LEFT JOIN?**

Returns all records from the left table and matching records from the right table. Non-matching right-side values appear as NULL.

**40. What is RIGHT JOIN?**

Returns all records from the right table and matching records from the left table.

**41. What is FULL OUTER JOIN?**

Returns matching and non-matching records from both tables.

**42. What is CROSS JOIN?**

Returns the Cartesian product of two tables.

Example: 3 students × 3 departments = 9 rows.

**43. What is SELF JOIN?**

A SELF JOIN joins a table with itself.

Example: Employee and Manager relationship.

**44. Difference between INNER JOIN and LEFT JOIN?**

- INNER JOIN: Only matching records.
- LEFT JOIN: All left-table records, including unmatched ones.

**45. Difference between UNION and JOIN?**

- JOIN combines columns from related tables.
- UNION combines rows from compatible SELECT results.

**46. What is UNION?**

UNION combines results of two SELECT queries and removes duplicate rows.

```
SELECT StudentName FROM Students
UNION
SELECT EmpName FROM Employee;
```

**47. What is UNION ALL?**

UNION ALL combines results and retains duplicate rows.

**48. Difference between UNION and UNION ALL?**

UNION removes duplicates; UNION ALL keeps duplicates and is generally faster because it does not remove them.

## **Part 6 – Aggregate Functions**

**49. What are Aggregate Functions?**

Aggregate functions perform calculations on multiple rows and return a single result.

**50. Name the important Aggregate Functions.**

| Function | Purpose            |
| -------- | ------------------ |
| COUNT()  | Counts rows        |
| SUM()    | Calculates total   |
| AVG()    | Calculates average |
| MIN()    | Finds minimum      |
| MAX()    | Finds maximum      |

**51. What is COUNT(\*)?**

Counts all rows in a table, including rows containing NULL values in individual columns.

**52. Difference between COUNT(\*) and COUNT(column)?**

- COUNT(\*) counts all rows.
- COUNT(column) counts only non-NULL values in that column.

**53. What is GROUP BY?**

GROUP BY groups rows with the same values into summary groups.

```
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employee
GROUP BY Department;
```

**54. What is HAVING?**

HAVING filters grouped results.

```
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employee
GROUP BY Department
HAVING COUNT(*) > 1;
```

**55. Can we use WHERE and HAVING together?**

Yes. WHERE filters individual rows first; HAVING filters the resulting groups.

**56. Can we use aggregate functions without GROUP BY?**

Yes. An aggregate query without GROUP BY calculates one result for the entire selected set.

## **Part 7 – SQL Functions**

**57. What are SQL Functions?**

SQL functions perform operations on data and return a value.

**58. What are String Functions?**

String functions manipulate character data.

Important SQL Server functions:

| Function    | Purpose                                            |
| ----------- | -------------------------------------------------- |
| UPPER()     | Converts to uppercase                              |
| LOWER()     | Converts to lowercase                              |
| LEN()       | Returns character count, excluding trailing spaces |
| SUBSTRING() | Extracts part of a string                          |
| LTRIM()     | Removes leading spaces                             |
| RTRIM()     | Removes trailing spaces                            |
| TRIM()      | Removes leading and trailing spaces                |
| REPLACE()   | Replaces specified text                            |
| CONCAT()    | Combines strings                                   |

**59. What are Date Functions?**

Functions used to work with date and time values.

Examples:

```
SELECT GETDATE();
SELECT SYSDATETIME();
SELECT YEAR(GETDATE());
SELECT MONTH(GETDATE());
SELECT DAY(GETDATE());
```

**60. What is DATEDIFF()?**

DATEDIFF calculates the difference between two dates in a specified date part.

```
SELECT DATEDIFF(YEAR, '2020-01-01', '2026-01-01');
```

**61. What is ISNULL()?**

ISNULL replaces a NULL value with a specified replacement value in SQL Server.

```
SELECT ISNULL(Department, 'Not Assigned')
FROM Employee;
```

**62. What is COALESCE()?**

COALESCE returns the first non-NULL expression from a list.

```
SELECT COALESCE(NULL, NULL, 'SQL');
```

**63. Difference between ISNULL() and COALESCE()?**

- ISNULL() accepts two arguments.
- COALESCE() accepts multiple expressions.
- COALESCE follows SQL standard behavior; SQL Server determines its result type based on data type precedence.

## **Part 8 – Subqueries**

**64. What is a Subquery?**

A Subquery is a query written inside another SQL query.

**65. What are the types of Subqueries?**

- Single-row subquery
- Multiple-row subquery
- Correlated subquery
- Nested subquery

**66. What is a Single-row Subquery?**

A subquery that returns one row.

```
SELECT *
FROM Employee
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employee
);
```

**67. What is a Multiple-row Subquery?**

A subquery that returns multiple rows, often used with IN, ANY, or ALL.

**68. What is a Correlated Subquery?**

A correlated subquery refers to columns from the outer query and is logically evaluated for each outer row.

**69. Difference between Subquery and JOIN?**

- Subquery uses one query inside another.
- JOIN combines data from multiple tables.
- Both can sometimes solve the same problem.

## **Part 9 – Views and Stored Procedures**

**70. What is a VIEW?**

A VIEW is a virtual table based on the result of a SQL query.

```
CREATE VIEW Employee_View AS
SELECT EmpName, Department, Salary
FROM Employee;
```

**71. Why do we use Views?**

- Simplify complex queries.
- Restrict access to selected columns or rows.
- Reuse query logic.

**72. Can we update a VIEW?**

Some views are updatable, depending on their definition and the operations performed. Not all views support updates.

**73. What is a Stored Procedure?**

A Stored Procedure is a saved group of SQL statements that can be executed when needed.

```
CREATE PROCEDURE GetEmployees
AS
BEGIN
    SELECT * FROM Employee;
END;
```

Execute:

```
EXEC GetEmployees;
```

**74. Advantages of Stored Procedures?**

- Reusability
- Easier maintenance
- Permission control
- Reduced repeated query submission

**75. Difference between View and Stored Procedure?**

| View                                   | Stored Procedure                |
| -------------------------------------- | ------------------------------- |
| Virtual table                          | Stored SQL program              |
| Queried using SELECT                   | Executed using EXEC             |
| Primarily represents a query           | Can perform multiple operations |
| No input parameters in a standard view | Can accept parameters           |

## **Part 10 – Advanced SQL**

**76. What is an Index?**

An Index is a database object that helps SQL Server find records more efficiently.

**77. What are the types of Indexes?**

Important SQL Server index types:

- Clustered Index
- Nonclustered Index
- Unique Index
- Composite Index
- Filtered Index

**78. What is a Clustered Index?**

A Clustered Index determines the logical order of data rows in the table based on its index key. A table can have only one clustered index.

**79. What is a Nonclustered Index?**

A Nonclustered Index stores index keys separately with row locators that help find the corresponding data rows. A table can have multiple nonclustered indexes.

**80. Difference between Clustered and Nonclustered Index?**

| Clustered                     | Nonclustered                                    |
| ----------------------------- | ----------------------------------------------- |
| Determines row storage order  | Separate index structure                        |
| One per table                 | Multiple per table                              |
| Leaf level contains data rows | Leaf level contains index keys and row locators |

**81. What is a CTE?**

CTE stands for Common Table Expression. It creates a temporary named result set for a single SQL statement.

```
WITH IT_Employees AS (
    SELECT *
    FROM Employee
    WHERE Department = 'IT'
)
SELECT * FROM IT_Employees;
```

**82. What is a Window Function?**

A Window Function performs calculations across related rows without combining them into one result row per group.

**83. What is ROW_NUMBER()?**

ROW_NUMBER assigns a unique sequential number to each row within the specified ordering.

```
SELECT
    EmpName,
    Salary,
    ROW_NUMBER() OVER (ORDER BY Salary DESC) AS RowNum
FROM Employee;
```

**84. Difference between ROW_NUMBER(), RANK() and DENSE_RANK()?**

| Function     | Behavior                                   |
| ------------ | ------------------------------------------ |
| ROW_NUMBER() | Unique sequential numbers                  |
| RANK()       | Same rank for ties; skips subsequent ranks |
| DENSE_RANK() | Same rank for ties; does not skip ranks    |

**85. What is CASE Statement?**

CASE performs conditional logic in a SQL query.

```
SELECT
    EmpName,
    Salary,
    CASE
        WHEN Salary >= 35000 THEN 'High'
        WHEN Salary >= 25000 THEN 'Medium'
        ELSE 'Low'
    END AS SalaryCategory
FROM Employee;
```

**86. What is a Trigger?**

A Trigger is a special stored program that automatically executes in response to specified database events.

**87. What are the types of Triggers in SQL Server?**

- DML Triggers: AFTER and INSTEAD OF.
- DDL Triggers.
- LOGON Triggers.

**88. What is a Transaction?**

A Transaction is a logical unit of database work that should be completed according to transaction rules.

**89. What are ACID Properties?**

| Property    | Meaning                                |
| ----------- | -------------------------------------- |
| Atomicity   | All operations succeed or none do      |
| Consistency | Database rules remain valid            |
| Isolation   | Concurrent transactions are controlled |
| Durability  | Committed changes persist              |

**90. What is COMMIT?**

COMMIT permanently saves changes made in the current transaction.

**91. What is ROLLBACK?**

ROLLBACK undoes uncommitted transaction changes.

**92. What is SAVE TRANSACTION?**

In SQL Server, SAVE TRANSACTION creates a savepoint inside an active transaction, allowing a partial rollback.

**93. What is Normalization?**

Normalization organizes data into related tables to reduce redundancy and improve data integrity.

**94. Explain 1NF, 2NF and 3NF.**

- 1NF: Each column contains atomic values.
- 2NF: 1NF + no partial dependency on a candidate key.
- 3NF: 2NF + no transitive dependency of non-key attributes on candidate keys.

**95. What is Denormalization?**

Denormalization intentionally combines or duplicates data to improve certain read performance requirements.

## **Part 11 – Most Important Practical Interview Queries**

Very important for placements

இந்த section ரொம்ப முக்கியம். Interviewer syntax மட்டும் கேட்காமல், problem கொடுத்து query எழுதச் சொல்லலாம்.

Assume `Employee` table has `EmpID`, `EmpName`, `Department`, `Salary`.

**96. How do you find the second-highest salary?**

```
SELECT MAX(Salary) AS SecondHighestSalary
FROM Employee
WHERE Salary < (
    SELECT MAX(Salary)
    FROM Employee
);
```

**97. How do you find the highest salary?**

```
SELECT TOP 1 *
FROM Employee
ORDER BY Salary DESC;
```

**98. How do you find the top 3 highest-paid employees?**

```
SELECT TOP 3 *
FROM Employee
ORDER BY Salary DESC;
```

**99. How do you find duplicate values in a column?**

Example: Duplicate employee names.

```
SELECT EmpName, COUNT(*) AS DuplicateCount
FROM Employee
GROUP BY EmpName
HAVING COUNT(*) > 1;
```

**100. How do you find employees earning more than the average salary?**

```
SELECT *
FROM Employee
WHERE Salary > (
    SELECT AVG(Salary)
    FROM Employee
);
```

**101. How do you find the department with the highest total salary?**

```
SELECT TOP 1
    Department,
    SUM(Salary) AS TotalSalary
FROM Employee
GROUP BY Department
ORDER BY TotalSalary DESC;
```

**102. How do you count employees in each department?**

```
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employee
GROUP BY Department;
```

**103. How do you find employees whose names start with R?**

```
SELECT *
FROM Employee
WHERE EmpName LIKE 'R%';
```

**104. How do you find employees whose salary is between 25000 and 40000?**

```
SELECT *
FROM Employee
WHERE Salary BETWEEN 25000 AND 40000;
```

**105. How do you find employees without a department?**

```
SELECT *
FROM Employee
WHERE Department IS NULL;
```

**106. How do you find the third-highest distinct salary?**

```
SELECT DISTINCT Salary
FROM Employee
ORDER BY Salary DESC
OFFSET 2 ROWS FETCH NEXT 1 ROW ONLY;
```

**107. How do you find employees who belong to the same department?**

```
SELECT
    E1.EmpName AS Employee1,
    E2.EmpName AS Employee2,
    E1.Department
FROM Employee E1
INNER JOIN Employee E2
ON E1.Department = E2.Department
AND E1.EmpID < E2.EmpID;
```

**108. How do you find departments having more than two employees?**

```
SELECT Department, COUNT(*) AS TotalEmployees
FROM Employee
GROUP BY Department
HAVING COUNT(*) > 2;
```

**109. How do you find the highest salary in each department?**

```
SELECT
    Department,
    MAX(Salary) AS HighestSalary
FROM Employee
GROUP BY Department;
```

**110. How do you find employees whose salary is greater than their department's average salary?**

```
SELECT E.*
FROM Employee E
WHERE E.Salary > (
    SELECT AVG(E2.Salary)
    FROM Employee E2
    WHERE E2.Department = E.Department
);
```

## **Part 12 – SQL Server Specific Interview Questions**

These are useful because you're learning Microsoft SQL Server.

**111. What is the difference between SQL and SQL Server?**

- SQL is a query language.
- SQL Server is a relational database management system developed by Microsoft.

**112. What is the difference between VARCHAR and CHAR?**

- CHAR has a fixed length.
- VARCHAR has a variable length.

**113. What is the difference between GETDATE() and SYSDATETIME()?**

- GETDATE() returns the current date and time as DATETIME.
- SYSDATETIME() returns the current date and time with higher fractional-second precision as DATETIME2.

**114. What is TOP in SQL Server?**

TOP limits the number of rows returned.

```
SELECT TOP 5 *
FROM Employee;
```

**115. What is IDENTITY?**

IDENTITY automatically generates sequential numeric values for a column.

```
CREATE TABLE Demo (
    ID INT IDENTITY(1,1) PRIMARY KEY,
    Name VARCHAR(50)
);
```

**116. What is the difference between DELETE and TRUNCATE regarding identity?**

DELETE does not normally reset the identity counter. TRUNCATE resets the identity counter to its seed value.

**117. What is a Temporary Table?**

A Temporary Table stores temporary data in SQL Server.

```
CREATE TABLE #TempEmployee (
    EmpID INT,
    EmpName VARCHAR(50)
);
```

**118. What is the difference between Local and Global Temporary Tables?**

- `#TempTable`: Local temporary table.
- `##TempTable`: Global temporary table.

**119. What is an Execution Plan?**

An Execution Plan shows how SQL Server executes a query, including operations used to retrieve data.

**120. What is Query Optimization?**

Query Optimization means improving SQL queries so they use database resources efficiently and execute faster.

## **Part 13 – Important differences to memorize**

| Question                     | Key answer                                                    |
| ---------------------------- | ------------------------------------------------------------- |
| SQL vs SQL Server            | Language vs DBMS                                              |
| DBMS vs RDBMS                | General database management vs relational database management |
| Primary Key vs Foreign Key   | Uniquely identifies vs establishes relationship               |
| WHERE vs HAVING              | Rows vs groups                                                |
| DELETE vs TRUNCATE           | Selected rows vs all rows                                     |
| UNION vs UNION ALL           | Removes duplicates vs keeps duplicates                        |
| CHAR vs VARCHAR              | Fixed vs variable length                                      |
| Clustered vs Nonclustered    | Row storage order vs separate index                           |
| RANK vs DENSE_RANK           | Rank gaps vs no rank gaps                                     |
| Stored Procedure vs Function | Procedure performs operations; function returns a value       |
| INNER JOIN vs LEFT JOIN      | Matching records vs all left records                          |
| COUNT(\*) vs COUNT(column)   | All rows vs non-NULL column values                            |


