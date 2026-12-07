# 01 · SQL, SQLite & SQL Injection (CWE-89)

> **Module path:** `04-databases-and-backend/01-sql-and-sqlite.md`

---

## Table of Contents

1. [Relational Database Fundamentals](#relational-database-fundamentals)
2. [SQLite — Lightweight Storage](#sqlite--lightweight-storage)
3. [Core SQL Operations](#core-sql-operations)
4. [Module 3 — SQL Injection (CWE-89)](#module-3--sql-injection-cwe-89)
5. [External References](#external-references)

---

## Relational Database Fundamentals

**SQL (Structured Query Language)** is the standard language used to interact with relational databases — retrieving, inserting, updating, and deleting data organized in tables of rows and columns.

| Concept | Description |
|---------|-------------|
| **Table** | A structured collection of data in rows (records) and columns (fields) |
| **Primary Key** | A unique identifier for each row in a table |
| **Foreign Key** | A field that links to the primary key of another table (relationships) |
| **Index** | A performance structure that speeds up query lookups |
| **Schema** | The blueprint defining a database's tables, columns, types, and constraints |

---

## SQLite — Lightweight Storage

SQLite is a **serverless, self-contained** relational database engine — the entire database is stored as a single `.db` file, making it ideal for mobile apps (React Native, Flutter) and small web projects.

```sql
-- Create a table
CREATE TABLE users (
    id      INTEGER PRIMARY KEY AUTOINCREMENT,
    name    TEXT    NOT NULL,
    email   TEXT    UNIQUE NOT NULL,
    created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

-- Insert a record
INSERT INTO users (name, email) VALUES ('Valderas', 'val@example.com');

-- Query with filter
SELECT * FROM users WHERE email = 'val@example.com';
```

---

## Core SQL Operations

### CRUD Reference

```sql
-- CREATE
INSERT INTO products (name, price) VALUES ('Laptop', 49999.00);

-- READ
SELECT name, price FROM products WHERE price < 50000 ORDER BY price ASC;

-- UPDATE
UPDATE products SET price = 45999.00 WHERE name = 'Laptop';

-- DELETE
DELETE FROM products WHERE id = 3;
```

### Joins

```sql
-- INNER JOIN — returns only matching rows
SELECT orders.id, users.name, orders.total
FROM orders
INNER JOIN users ON orders.user_id = users.id;

-- LEFT JOIN — all rows from left table, matched from right
SELECT users.name, orders.total
FROM users
LEFT JOIN orders ON users.id = orders.user_id;
```

---

## Module 3 — SQL Injection (CWE-89)

### Key Definitions

| Term | Definition |
|------|-----------|
| **SQL Injection (CWE-89)** | A vulnerability that occurs when software constructs an SQL command using external input without neutralizing special characters, allowing attackers to inject malicious SQL code. |
| **String Concatenation** | Directly joining user input into a query string — the root cause of SQLi. |
| **Prepared Statement** | A parameterized query that separates SQL code from user data; the most effective defense. |

---

### The Core Vulnerability

```python
# ❌ VULNERABLE — string concatenation
username = input("Username: ")
password = input("Password: ")

query = "SELECT * FROM users WHERE username='" + username + "' AND password='" + password + "'"
# Attacker input: username = ' OR '1'='1
# Resulting query: SELECT * FROM users WHERE username='' OR '1'='1' AND password=''
# → Returns ALL rows, bypassing authentication!
```

**Characters that break SQL logic:**

| Character | Effect |
|-----------|--------|
| `'` | Closes a string literal — opens injection point |
| `;` | Terminates the statement — allows chaining |
| `--` | SQL comment — silences the rest of the query |
| `/*` `*/` | Block comment — can hide injection payload |

---

### Classic Attack Examples

#### 1. Authentication Bypass

```sql
-- Attacker input in username field:
' OR '1'='1

-- Resulting query:
SELECT * FROM users WHERE username='' OR '1'='1' AND password=''
-- '1'='1' is always TRUE → logs in as first user in the database
```

#### 2. UNION-Based Data Extraction

```sql
-- Attacker discovers column count and types, then:
' UNION SELECT username, password, NULL FROM users--

-- Server returns: all usernames and passwords from the users table
```

#### 3. Blind SQL Injection

```sql
-- When no visible output, attacker infers data via TRUE/FALSE responses:
' AND SUBSTRING((SELECT password FROM users LIMIT 1),1,1)='a'--
-- If page loads normally → first char of password is 'a'
```

---

### Dangers & Impact

```
┌────────────────────────────────────────────┐
│           SQL INJECTION IMPACT             │
├────────────────────────────────────────────┤
│  • Data Breach — credentials, credit cards  │
│  • Data Loss / Corruption                  │
│  • Loss of Accountability (audit trails)   │
│  • Denial of Service (DoS)                 │
│  • Full System Compromise (xp_cmdshell)    │
└────────────────────────────────────────────┘
```

---

### Mitigation Strategies

#### ✅ 1. Prepared Statements (Parameterized Queries) — **Most Effective**

```python
# Python with SQLite3 — SAFE
import sqlite3

conn = sqlite3.connect("app.db")
cursor = conn.cursor()

username = input("Username: ")
password = input("Password: ")

# ? placeholders — input is NEVER treated as SQL code
cursor.execute(
    "SELECT * FROM users WHERE username = ? AND password = ?",
    (username, password)
)
user = cursor.fetchone()
```

```javascript
// Node.js with better-sqlite3 — SAFE
const stmt = db.prepare('SELECT * FROM users WHERE username = ? AND password = ?');
const user = stmt.get(username, password);
```

#### ✅ 2. Input Validation

```python
import re

def validate_username(username: str) -> bool:
    # Allowlist: only alphanumeric + underscore, 3–20 chars
    return bool(re.match(r'^[a-zA-Z0-9_]{3,20}$', username))
```

#### ✅ 3. Stored Procedures (when not dynamically concatenated)

```sql
CREATE PROCEDURE GetUser(@username NVARCHAR(50), @password NVARCHAR(50))
AS
BEGIN
    SELECT * FROM users
    WHERE username = @username AND password = @password;
END
```

#### ⚠️ 4. Escaping Input (Less Secure Fallback)

```python
# Adds backslash before special characters — less reliable than parameterization
safe_input = username.replace("'", "\\'")
```

### Mitigation Priority

```
BEST  ──── Prepared Statements / Parameterized Queries
       ├── Input Validation (allowlist, type, length, format)
       ├── Stored Procedures (pre-compiled, no concatenation)
WORST ──── Escaping Input (last resort only)
```

---

## External References

1. [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
2. [CWE-89: SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
3. [SQLite Official Documentation](https://www.sqlite.org/docs.html)

---

*← Back to [README](../README.md) · Next: [Supabase Integration](02-supabase-integration.md) →*
