# Appendix A: SQL Keywords Glossary

## Data Definition Language (DDL)

**ALTER** - Modify database structure
```sql
ALTER TABLE users ADD COLUMN age INT;
```

**CREATE** - Create database objects
```sql
CREATE TABLE users (id INT PRIMARY KEY);
```

**DROP** - Delete database objects
```sql
DROP TABLE old_data;
```

**RENAME** - Rename database objects
```sql
RENAME TABLE old_name TO new_name;
```

**TRUNCATE** - Remove all rows from table
```sql
TRUNCATE TABLE temp_data;
```

## Data Manipulation Language (DML)

**DELETE** - Remove rows
```sql
DELETE FROM users WHERE id = 1;
```

**INSERT** - Add new rows
```sql
INSERT INTO users (name) VALUES ('John');
```

**REPLACE** - Insert or update
```sql
REPLACE INTO users (id, name) VALUES (1, 'Jane');
```

**SELECT** - Retrieve data
```sql
SELECT * FROM users;
```

**UPDATE** - Modify existing rows
```sql
UPDATE users SET name = 'Jane' WHERE id = 1;
```

## Data Query Language (DQL)

**FROM** - Specify tables
```sql
SELECT * FROM users;
```

**WHERE** - Filter conditions
```sql
SELECT * FROM users WHERE age > 18;
```

**GROUP BY** - Group rows
```sql
SELECT city, COUNT(*) FROM users GROUP BY city;
```

**HAVING** - Filter groups
```sql
SELECT city, COUNT(*) FROM users GROUP BY city HAVING COUNT(*) > 10;
```

**ORDER BY** - Sort results
```sql
SELECT * FROM users ORDER BY name ASC;
```

**LIMIT** - Restrict result count
```sql
SELECT * FROM users LIMIT 10;
```

## Join Keywords

**INNER JOIN** - Matching rows from both tables
```sql
SELECT * FROM users INNER JOIN orders ON users.id = orders.user_id;
```

**LEFT JOIN** - All rows from left table
```sql
SELECT * FROM users LEFT JOIN orders ON users.id = orders.user_id;
```

**RIGHT JOIN** - All rows from right table
```sql
SELECT * FROM users RIGHT JOIN orders ON users.id = orders.user_id;
```

**CROSS JOIN** - Cartesian product
```sql
SELECT * FROM colors CROSS JOIN sizes;
```

**NATURAL JOIN** - Join on same-named columns
```sql
SELECT * FROM users NATURAL JOIN profiles;
```

## Set Operations

**UNION** - Combine unique results
```sql
SELECT name FROM customers UNION SELECT name FROM suppliers;
```

**UNION ALL** - Combine all results
```sql
SELECT name FROM customers UNION ALL SELECT name FROM suppliers;
```

## Subquery Keywords

**EXISTS** - Check for row existence
```sql
SELECT * FROM users WHERE EXISTS (SELECT 1 FROM orders WHERE orders.user_id = users.id);
```

**IN** - Value in list
```sql
SELECT * FROM users WHERE id IN (1, 2, 3);
```

**ANY/SOME** - Compare to any value
```sql
SELECT * FROM products WHERE price > ANY (SELECT price FROM discounted_products);
```

**ALL** - Compare to all values
```sql
SELECT * FROM products WHERE price > ALL (SELECT price FROM competitor_products);
```

## Transaction Control

**BEGIN/START TRANSACTION** - Start transaction
```sql
START TRANSACTION;
```

**COMMIT** - Save changes
```sql
COMMIT;
```

**ROLLBACK** - Undo changes
```sql
ROLLBACK;
```

**SAVEPOINT** - Set rollback point
```sql
SAVEPOINT sp1;
```

**SET TRANSACTION** - Set transaction properties
```sql
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

## Data Control Language (DCL)

**GRANT** - Give permissions
```sql
GRANT SELECT, INSERT ON mydb.* TO 'user'@'localhost';
```

**REVOKE** - Remove permissions
```sql
REVOKE INSERT ON mydb.* FROM 'user'@'localhost';
```

**FLUSH PRIVILEGES** - Reload permissions
```sql
FLUSH PRIVILEGES;
```

## Constraints

**PRIMARY KEY** - Unique identifier
```sql
CREATE TABLE users (id INT PRIMARY KEY);
```

**FOREIGN KEY** - Reference to another table
```sql
FOREIGN KEY (user_id) REFERENCES users(id);
```

**UNIQUE** - No duplicate values
```sql
CREATE TABLE users (email VARCHAR(100) UNIQUE);
```

**NOT NULL** - Required field
```sql
CREATE TABLE users (name VARCHAR(100) NOT NULL);
```

**CHECK** - Validate values
```sql
CREATE TABLE users (age INT CHECK (age >= 18));
```

**DEFAULT** - Default value
```sql
CREATE TABLE users (status VARCHAR(20) DEFAULT 'active');
```

## Index Keywords

**INDEX/KEY** - Create index
```sql
CREATE INDEX idx_email ON users(email);
```

**FULLTEXT** - Full-text search index
```sql
CREATE FULLTEXT INDEX idx_content ON articles(title, body);
```

**SPATIAL** - Geographic index
```sql
CREATE SPATIAL INDEX idx_location ON stores(coordinates);
```

## Operators

**AND** - Logical AND
```sql
WHERE age > 18 AND status = 'active';
```

**OR** - Logical OR
```sql
WHERE category = 'electronics' OR category = 'computers';
```

**NOT** - Logical NOT
```sql
WHERE NOT status = 'deleted';
```

**BETWEEN** - Range check
```sql
WHERE price BETWEEN 10 AND 100;
```

**LIKE** - Pattern matching
```sql
WHERE name LIKE 'John%';
```

**IS NULL** - Null check
```sql
WHERE phone IS NULL;
```

## Functions Keywords

**AS** - Alias
```sql
SELECT name AS customer_name FROM users;
```

**CASE** - Conditional logic
```sql
CASE WHEN age < 18 THEN 'minor' ELSE 'adult' END;
```

**DISTINCT** - Unique values
```sql
SELECT DISTINCT city FROM users;
```

**CAST** - Type conversion
```sql
SELECT CAST(price AS CHAR) FROM products;
```

## Window Functions (MySQL 8.0+)

**OVER** - Define window
```sql
SELECT name, ROW_NUMBER() OVER (ORDER BY score DESC) AS rank FROM players;
```

**PARTITION BY** - Window groups
```sql
RANK() OVER (PARTITION BY category ORDER BY price);
```

**ROW_NUMBER()** - Sequential number
```sql
ROW_NUMBER() OVER (ORDER BY id);
```

**RANK()** - Ranking with gaps
```sql
RANK() OVER (ORDER BY score DESC);
```

**DENSE_RANK()** - Ranking without gaps
```sql
DENSE_RANK() OVER (ORDER BY score DESC);
```

## Common Table Expressions (MySQL 8.0+)

**WITH** - Define CTE
```sql
WITH cte AS (SELECT * FROM users WHERE active = 1)
SELECT * FROM cte;
```

**RECURSIVE** - Recursive CTE
```sql
WITH RECURSIVE cte AS (...)
```

## Miscellaneous

**AUTO_INCREMENT** - Auto-generate values
```sql
id INT AUTO_INCREMENT PRIMARY KEY;
```

**BINARY** - Case-sensitive comparison
```sql
WHERE BINARY name = 'John';
```

**COLLATE** - Set collation
```sql
ORDER BY name COLLATE utf8mb4_bin;
```

**DESCRIBE/DESC** - Show table structure
```sql
DESCRIBE users;
```

**EXPLAIN** - Show query execution plan
```sql
EXPLAIN SELECT * FROM users WHERE id = 1;
```

**SHOW** - Display information
```sql
SHOW TABLES;
SHOW DATABASES;
```

**USE** - Select database
```sql
USE mydb;
```

---

*Next: [Appendix B: Resources and Further Reading](appendix-b-resources.md)*