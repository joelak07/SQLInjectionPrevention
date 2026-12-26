# SQL Injection Prevention

A small demo of how to protect a login form against **SQL injection** by using **parameterized queries**. It is made up of a mock banking login page ("Maze Bank") and an Express + MySQL backend that never concatenates user input into SQL.

## Why it matters

A vulnerable login builds the query by string concatenation:

```js
// ❌ Vulnerable
const query = "SELECT * FROM users WHERE username = '" + username +
              "' AND password = '" + password + "'";
```

Entering `' OR '1'='1` as the password makes the `WHERE` clause always true, which logs the attacker in.

This project uses placeholders instead, so the driver escapes the values and treats them as data, never as SQL:

```js
// ✅ Safe: parameterized query
const query = "SELECT * FROM users WHERE username = ? AND password = ?";
db.query(query, [username, password], callback);
```

## Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | HTML, CSS, vanilla JavaScript (Fetch API) |
| Backend | Node.js, Express |
| Database | MySQL (`mysql` driver) |

## Repository Contents

| File | Description |
|------|-------------|
| `index.html`, `styles.css` | Login page UI |
| `script.js` | Standalone front-end demo with hard-coded credentials, so the page can be previewed without a backend |
| `SQLInjectionPrevention-main.rar` | Full project, including the Express backend (`sample.js`), `package.json`, and the version of `script.js` that calls the API |

## Running the full project

1. Extract `SQLInjectionPrevention-main.rar`.
2. Create the database and a test user in MySQL:

   ```sql
   CREATE DATABASE sqlinjection;
   USE sqlinjection;
   CREATE TABLE users (
     id INT AUTO_INCREMENT PRIMARY KEY,
     username VARCHAR(50) NOT NULL,
     password VARCHAR(255) NOT NULL
   );
   INSERT INTO users (username, password) VALUES ('joel', '1234');
   ```

3. Update the MySQL connection settings (`host`, `user`, `password`) in `sample.js`.
4. Install the dependencies and start the backend:

   ```bash
   npm install
   node sample.js     # listens on http://localhost:5500
   ```

5. Open `index.html` in a browser and log in. Try an injection payload such as `' OR '1'='1`: it is rejected.

## API

| Method | Endpoint | Body | Response |
|--------|----------|------|----------|
| `POST` | `/login` | `{ "username": "...", "password": "..." }` | `200 { message }` on success, `401 { error }` on bad credentials |

## Possible improvements

- Hash passwords with bcrypt instead of storing plain text
- Load database credentials from environment variables
- Add rate limiting on `/login`
