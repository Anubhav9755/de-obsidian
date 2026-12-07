DBMS 

**1. DBMS vs File System?**  
DBMS provides security, querying, concurrency and backup, while file systems mainly store data in files.  
_Example:_ Managing student records using PostgreSQL vs storing them in Excel files.

**2. DBMS vs RDBMS?**  
DBMS manages data in different forms, while RDBMS stores data in related tables using keys and SQL.  
_Example:_ MongoDB is a DBMS (NoSQL), while MySQL and PostgreSQL are RDBMS.

**3. Types of Keys?**

- **Super Key:** Uniquely identifies a row. Example: `{Student_ID, Name}`.
- **Candidate Key:** Minimal super key. Example: `Student_ID`.
- **Primary Key:** Selected candidate key. Example: `Student_ID`.
- **Foreign Key:** References another table's key. Example: `Department_ID`.
- **Unique Key:** Prevents duplicate values. Example: `Email`.

**4. Can a table have two primary keys?**  
No, a table can have only one primary key, but it can consist of multiple columns.  
_Example:_ `(Student_ID, Course_ID)` together form a composite primary key in an Enrolment table.

**5. What is Normalisation and Why?**  
Normalisation organises data into multiple tables to reduce redundancy and prevent insertion, deletion and update anomalies.  
_Example:_ Instead of repeating department details for every student, store them in a separate Department table.

**6. Explain 1NF, 2NF, 3NF.**

- **1NF:** Each cell contains a single value. Example: Store phone numbers separately instead of `9876, 8765` in one cell.
- **2NF:** 1NF + no partial dependency. Example: Course_Name should depend on Course_ID, not Student_ID in a composite-key table.
- **3NF:** 2NF + no transitive dependency. Example: Student_ID → Department_ID → Department_Name; store department details separately.

**7. What is BCNF?**  
BCNF is a stricter version of 3NF where every determinant must be a super key.  
_Example:_ If `Teacher → Subject`, Teacher must be a super key in that relation.

**8. When do you Denormalise?**  
Denormalisation combines or duplicates data to improve read performance when joins become expensive.  
_Example:_ Storing customer name directly in an Orders table for faster reporting.

**9. What is ACID?**

- **Atomicity:** All operations happen or none. Example: Money debit and credit both succeed.
- **Consistency:** Database remains valid. Example: Account balance cannot violate defined constraints.
- **Isolation:** Transactions don't interfere. Example: Two users booking the same seat safely.
- **Durability:** Committed data survives crashes. Example: A completed bank transfer remains saved.

**10. What is a Transaction? COMMIT, ROLLBACK, SAVEPOINT?**  
A transaction is a group of SQL operations treated as one unit.  
_Example:_ Transfer ₹500 between accounts: COMMIT saves changes, ROLLBACK cancels them, and SAVEPOINT allows partial rollback.

**11. What are Isolation Levels?**

- **Read Uncommitted:** Can read uncommitted data.
- **Read Committed:** Reads only committed data.
- **Repeatable Read:** Repeated reads of the same row remain consistent.
- **Serializable:** Transactions behave as if executed one by one.  
    _Example:_ PostgreSQL uses Read Committed by default.


**12. Dirty Read, Non-repeatable Read, Phantom Read?**

- **Dirty Read:** Transaction A reads uncommitted data from B. Example: Reading a balance that B later rolls back.
    
- **Non-repeatable Read:** Same row gives different values. Example: Account balance changes between two reads.
    
- **Phantom Read:** New rows appear in repeated queries. Example: A second transaction inserts another employee with salary above ₹50,000.
    

**13. What is a Deadlock?**  
A deadlock occurs when two transactions wait for resources locked by each other.  
_Example:_ T1 locks Account A and waits for B, while T2 locks B and waits for A.

**14. Shared vs Exclusive Locks? Optimistic vs Pessimistic Locking?**

- **Shared Lock:** Multiple transactions can read. Example: Multiple users viewing a record.
    
- **Exclusive Lock:** Prevents conflicting access. Example: Updating an account balance.
    
- **Pessimistic:** Locks data before modifying it.
    
- **Optimistic:** Checks for conflicts before saving, often using a version column.
    

**15. What is an Index and its Trade-off?**  
An index speeds up searching but requires additional storage and slows down writes.  
_Example:_ An index on `email` makes `SELECT * FROM users WHERE email = 'a@gmail.com'` faster.

**16. Clustered vs Non-clustered Index?**  
A clustered index determines the organisation of table data, while a non-clustered index stores a separate lookup structure.  
_Example:_ A book's pages arranged by roll number vs an index at the back pointing to page numbers.

**17. B-tree Index vs Hash Index?**  
B-tree supports equality, range and sorting queries, while Hash mainly supports equality searches.  
_Example:_ B-tree supports `salary > 50000`; Hash is useful for `id = 101`.

**18. Types of Joins?**

- **INNER JOIN:** Only matching rows. Example: Students with departments.
    
- **LEFT JOIN:** All left-table rows. Example: All students, even without departments.
    
- **RIGHT JOIN:** All right-table rows.
    
- **FULL JOIN:** All rows from both tables.
    
- **CROSS JOIN:** Every possible combination.
    
- **SELF JOIN:** Table joined with itself. Example: Employees and their managers.
    

**19. WHERE vs HAVING?**  
WHERE filters rows before grouping, while HAVING filters groups after aggregation.  
_Example:_ `WHERE salary > 30000` filters employees; `HAVING COUNT(*) > 5` filters departments with more than five employees.

**20. DELETE vs TRUNCATE vs DROP?**

- **DELETE:** Removes selected rows. Example: `DELETE FROM students WHERE id = 5;`
    
- **TRUNCATE:** Removes all rows. Example: `TRUNCATE TABLE students;`
    
- **DROP:** Removes the entire table. Example: `DROP TABLE students;`
    

**21. DDL, DML, DCL, TCL?**

- **DDL:** Defines structure. Example: `CREATE TABLE`.
    
- **DML:** Manipulates data. Example: `INSERT INTO`.
    
- **DCL:** Controls permissions. Example: `GRANT SELECT`.
    
- **TCL:** Controls transactions. Example: `COMMIT`.
    

**22. View vs Materialized View?**  
A view stores a query, while a materialized view stores its result physically and requires refreshing.  
_Example:_ A view calculates employee salaries whenever queried; a materialized view stores the calculated salary summary.

**23. Stored Procedure vs Function vs Trigger?**

- **Procedure:** Executes stored logic. Example: Procedure to transfer money.
    
- **Function:** Returns a value. Example: Function to calculate annual salary.
    
- **Trigger:** Runs automatically on an event. Example: Automatically recording deleted employees in an audit table.
    

**24. How does SQL Treat NULL?**  
NULL represents missing or unknown data. Use `IS NULL` instead of `= NULL`.  
_Example:_ `SELECT * FROM students WHERE phone IS NULL;`

**25. GROUP BY and Aggregate Functions?**  
GROUP BY groups rows with common values, while aggregate functions calculate results for each group.  
_Example:_ `SELECT department, AVG(salary) FROM employees GROUP BY department;`

**26. Subquery vs Join; What is a Correlated Subquery?**  
A subquery is a query inside another query, while JOIN combines rows from tables. A correlated subquery refers to the outer query.  
_Example:_ Find employees earning more than their department's average salary using a correlated subquery.

**27. UNION vs UNION ALL?**  
UNION combines query results and removes duplicates, whereas UNION ALL keeps duplicates.  
_Example:_ Combining student lists from two colleges using `UNION ALL` retains students appearing in both lists.

**28. ER Model and Cardinality?**  
An ER model represents entities, attributes and relationships. Cardinality defines how entities are related.  
_Example:_ One department has many employees (1:M); one student can enrol in many courses (M:N).

**29. OLTP vs OLAP?**  
OLTP handles daily transactions, while OLAP handles analytical queries and reporting.  
_Example:_ Banking transactions are OLTP; analysing yearly bank transactions is OLAP.

**30. SQL vs NoSQL, CAP, Sharding vs Replication?**

- **SQL:** Stores structured relational data. Example: PostgreSQL.
    
- **NoSQL:** Supports flexible data models. Example: MongoDB.
    
- **CAP:** During a network partition, a distributed system chooses between consistency and availability. Example: A distributed database may reject some requests to maintain consistency.
    
- **Sharding:** Splits data across servers. Example: Users with IDs 1–1000 on Server 1.
    
- **Replication:** Copies data across servers. Example: Maintaining the same database on primary and replica servers.