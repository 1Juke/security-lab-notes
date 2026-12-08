# Database SQL Basics

2026-12-08 · TryHackMe

## What I learned

Basic SQL, a recap of the foundations:

- A database stores data in tables, made of rows and columns.
- `SELECT` reads data, and `WHERE` filters which rows come back.
- `INSERT` adds rows, `UPDATE` changes them, `DELETE` removes them.
- Common extras: `ORDER BY` to sort, `LIMIT` to cap the number of rows, and operators like `=` and `LIKE` for matching text.

## Why it matters

Most web apps store their data in an SQL database, and the app builds queries from user input. That is the ground for SQL injection (SQLi): when input is dropped into a query without care, an attacker can change what the query does, for example bypass a login or read data they shouldn't. Knowing how `SELECT ... WHERE ...` works makes it clear how injecting into a WHERE clause can break the intended logic. SQLi is one of the most impactful web vulnerabilities, so this is a foundation to build on.

## Next

- PortSwigger SQL injection labs, after the access control labs.
