# Short Response: JOIN Queries and Connecting to Postgres

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is the difference between `INNER JOIN` and `LEFT JOIN`? Give a concrete example of when you would use each.

**Your answer:**

`INNER JOIN` returns only the rows where there is a match in both tables, while `LEFT JOIN` returns all rows from the left table and any matching rows from the right table, filling in `NULL` for columns where no match exists. You'd use an `INNER JOIN` when you only care about records that have a relationship on both sides, like fetching orders along with their associated customer info. You'd use a `LEFT JOIN` when you want to preserve all records from the left table regardless of whether a match exists, like listing all users and showing their most recent order even if some users have never placed one.

---

## Question 2

Look at this query. What will it return, and why do users with zero bookmarks still appear in the results?

```sql
SELECT users.username, COUNT(bookmarks.bookmark_id) AS total_bookmarks
FROM users
LEFT JOIN bookmarks ON users.user_id = bookmarks.user_id
GROUP BY users.user_id;
```

**Your answer:**

This **query** returns each user's username alongside a count of how many bookmarks they have. It uses a `LEFT JOIN`, so every user row is preserved even when there's no matching row in the bookmarks table, those unmatched bookmark columns come back as `NULL`. The `COUNT(bookmarks.bookmark_id)` call is what makes zero-bookmark users show `0` instead of `NULL`, because `COUNT` ignores `NULL` values and returns `0` when there's nothing to count. **Grouping by** `users.user_id` ensures each user gets exactly one aggregated row in the result.

---

## Question 3

What is the `pg` library and why can't you write SQL directly in a `.js` file without it? And what is a connection pool?

**Your answer:**

`pg` is a `Node.js` library that acts as a driver for communicating with a **PostgreSQL** database. **JavaScript** on its own has no built-in way to speak to **PostgreSQL**, so without pg, your .js file has no mechanism to send queries or receive results. A **connection pool** is a cache of reusable database connections managed by pg so your app doesn't have to open and close a fresh connection on every single query.

---

## Question 4

What is a parameterized query and what problem does it solve? Rewrite the unsafe query below as a safe parameterized query using `pg`:

```js
// Unsafe — never do this!
pool.query(`SELECT * FROM users WHERE username = '${username}'`);
```

**Your answer:**

A **parameterized query** separates the **SQL** structure from the user-supplied data by passing values as arguments rather than interpolating them directly into the query string. The problem it solves is **SQL injection**, if you concatenate user input directly into a query string, a malicious user could input something like `' OR '1'='1` and manipulate the query logic entirely. With parameterized queries, `pg` sends the query template and the values separately to Postgres, which treats the values as pure data and never interprets them as SQL. 

```js
pool.query(`SELECT * FROM users WHERE username = $1`, [username]);
```

---
