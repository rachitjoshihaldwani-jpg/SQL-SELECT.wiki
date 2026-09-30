
# Introduction

[Dates](https://www.tpointtech.com/sql-select-date) are commonly stored in SQL databases for recording information such as employee joining dates, customer registrations, orders, payments, appointments, and transaction dates.

The SELECT statement can be used to retrieve date values from a database and, together with the WHERE clause and date functions, can filter records based on specific dates or date ranges.

In this guide, we will learn how to select and filter dates using SQL with practical examples.

**What Is a Date in SQL?**

A date represents a calendar date, usually in the format:

YYYY-MM-DD

For example:

2026-09-30

SQL databases can also provide data types that store both dates and times. The exact data types and functions can differ between database systems such as MySQL, SQL Server, PostgreSQL, and Oracle.

**Sample Table**

Let's assume that we have an employees table containing employee information.

CREATE TABLE employees (
    employee_id INT,
    employee_name VARCHAR(100),
    joining_date DATE
);

We can insert some sample records:

INSERT INTO employees (employee_id, employee_name, joining_date)
VALUES
(1, 'Rahul', '2024-01-15'),
(2, 'Priya', '2024-03-20'),
(3, 'Amit', '2024-06-10'),
(4, 'Neha', '2024-09-25');

**Selecting a Date Column**

The simplest way to retrieve dates is to use the SELECT statement.

SELECT joining_date
FROM employees;

This query returns the joining_date value for every employee.

You can also select multiple columns:

SELECT employee_name, joining_date
FROM employees;
Selecting All Records With Dates

To retrieve all columns, use the asterisk (*):

SELECT *
FROM employees;

This returns all columns and records from the employees table, including the date column.

**Selecting Records for a Specific Date**

The WHERE clause can be used to retrieve records that match a particular date.

SELECT *
FROM employees
WHERE joining_date = '2024-03-20';

This query returns employees whose joining date is March 20, 2024.

**Filtering Dates Using Greater Than**

You can retrieve records after a particular date using the > operator.

SELECT *
FROM employees
WHERE joining_date > '2024-03-01';

This returns employees who joined after March 1, 2024.

**Filtering Dates Using Less Than**

The < operator can be used to find records before a particular date.

SELECT *
FROM employees
WHERE joining_date < '2024-07-01';

This query returns employees who joined before July 1, 2024.

Using Greater Than or Equal To

The >= operator includes the specified date.

SELECT *
FROM employees
WHERE joining_date >= '2024-06-10';

This includes records where the joining date is June 10, 2024 or later.

Using Less Than or Equal To

Similarly, the <= operator can be used to select dates before or on a specified date.

SELECT *
FROM employees
WHERE joining_date <= '2024-06-10';
Selecting Dates Between Two Dates

The BETWEEN operator is useful when you want to retrieve records within a date range.

SELECT *
FROM employees
WHERE joining_date BETWEEN '2024-01-01' AND '2024-06-30';

This query selects employees whose joining dates fall between January 1 and June 30, 2024.

**Using AND With Dates**

You can also use comparison operators with AND.

SELECT *
FROM employees
WHERE joining_date >= '2024-01-01'
AND joining_date <= '2024-06-30';

This provides another way to filter records within a date range.

**Sorting Records by Date**

The ORDER BY clause can be used to sort date values.

Ascending Order
SELECT *
FROM employees
ORDER BY joining_date ASC;

This displays the oldest dates first.

Descending Order
SELECT *
FROM employees
ORDER BY joining_date DESC;

This displays the newest dates first.

**Selecting the Most Recent Date**

The MAX() function can be used to find the latest date in a column.

SELECT MAX(joining_date) AS latest_joining_date
FROM employees;

This returns the most recent joining date stored in the table.

**Selecting the Earliest Date**

The MIN() function returns the earliest date.

SELECT MIN(joining_date) AS earliest_joining_date
FROM employees;
Working With the Current Date

Many SQL database systems provide a function for obtaining the current date. The exact function depends on the database system.

For example, in MySQL:

SELECT CURDATE();

In PostgreSQL:

SELECT CURRENT_DATE;

In SQL Server:

SELECT CAST(GETDATE() AS DATE);

Always check the documentation for the specific database system you are using because date functions are not identical across SQL implementations.

Extracting Year From a Date

In databases that support the YEAR() function, you can extract the year from a date.

SELECT employee_name, YEAR(joining_date) AS joining_year
FROM employees;

For example, this can be useful when you want to group or filter employees based on their joining year.

**Extracting Month From a Date**

Similarly, the MONTH() function can be used in systems that support it.

SELECT employee_name, MONTH(joining_date) AS joining_month
FROM employees;
Extracting Day From a Date

The DAY() function can be used in supported SQL systems to retrieve the day portion of a date.

SELECT employee_name, DAY(joining_date) AS joining_day
FROM employees;
Finding Records From a Particular Year

You can filter records based on the year of a date.

For example:

SELECT *
FROM employees
WHERE YEAR(joining_date) = 2024;

This approach is convenient for simple queries, although the exact syntax can vary between database systems.

**Date and Time Values**

Some database columns contain both a date and a time, for example:

2024-09-25 14:30:00

When filtering these columns, you need to consider both the date and time portions.

For example, in MySQL:

SELECT *
FROM orders
WHERE DATE(order_date) = '2024-09-25';

This extracts the date portion before comparing it.

For large tables, however, applying a function directly to a column can affect index usage. A range condition may be preferable in performance-sensitive queries.

**Common Mistakes When Working With SQL Dates**

**1. Using an Incorrect Date Format**

A common date representation is:

YYYY-MM-DD

For example:

2024-09-25

Using a consistent and database-appropriate format helps avoid ambiguity.

**2. Forgetting the Time Portion**

If a column stores both date and time, comparing it directly with a date may not always produce the expected result.

**3. Mixing Database-Specific Functions**

Date functions differ between MySQL, PostgreSQL, SQL Server, Oracle, and other database systems.

For example, functions used to obtain the current date or extract parts of a date may have different names or syntax.

**4. Ignoring Index Performance**

When working with large datasets, applying functions to indexed date columns can sometimes prevent efficient index usage.

For example, instead of:

SELECT *
FROM orders
WHERE DATE(order_date) = '2024-09-25';

a range-based query may be more appropriate when order_date contains both date and time:

SELECT *
FROM orders
WHERE order_date >= '2024-09-25 00:00:00'
AND order_date < '2024-09-26 00:00:00';

The exact syntax should be adjusted according to the database system and column type.

**Practical Example**

Suppose an orders table contains:

CREATE TABLE orders (
    order_id INT,
    customer_name VARCHAR(100),
    order_date DATE
);

To find orders placed after June 1, 2024:

SELECT *
FROM orders
WHERE order_date > '2024-06-01';

To find orders placed during June 2024:

SELECT *
FROM orders
WHERE order_date BETWEEN '2024-06-01' AND '2024-06-30';

To display the newest orders first:

SELECT *
FROM orders
ORDER BY order_date DESC;

To find the latest order date:

SELECT MAX(order_date) AS latest_order
FROM orders;

These simple queries demonstrate how SELECT, WHERE, BETWEEN, ORDER BY, and aggregate functions can be combined to work with date values.

**Conclusion**

SQL provides several ways to select, compare, filter, and sort date values. The SELECT statement retrieves date columns, while WHERE can filter records based on specific dates or date ranges. Operators such as >, <, >=, <=, and BETWEEN are particularly useful when working with dates.

Date functions can also help extract or manipulate parts of a date, but their syntax differs between database systems. When working with large datasets, it is also important to consider indexing and query performance.

Understanding SQL date operations is useful for applications involving employees, customers, orders, transactions, reports, and other time-based data.

