# Library Management System (Beginner-Friendly)

This is a simple DBMS project titled **"Library Management System"** built with:

- **Frontend:** HTML, Tailwind CSS (CDN), and JavaScript (vanilla)
- **Backend:** PHP (mysqli, procedural) and MySQL
- **Database:** Stores **members**, **books**, and **transactions**
- **Features:** Add/list/delete members & books, borrow & return books, list/delete transactions
- **Validation:** Basic input validation on the frontend and backend
- **Structure:** Code is organized inside a folder named **DBMS PROJECT**
- **Goal:** Keep things simple for beginners. No frameworks, no advanced patterns.

## Folder Structure

```
DBMS PROJECT/
├─ frontend/
│  ├─ index.html
│  └─ js/
│     └─ app.js
├─ backend/
│  ├─ db.php
│  ├─ add_member.php
│  ├─ list_members.php
│  ├─ delete_member.php
│  ├─ add_book.php
│  ├─ list_books.php
│  ├─ delete_book.php
│  ├─ borrow_book.php
│  ├─ return_book.php
│  ├─ list_transactions.php
│  └─ delete_transaction.php
├─ sql/
│  └─ schema.sql
└─ tests/
   └─ sample_data.sql
```

## Quick Start

1. **Create database and tables**  
   - Create a MySQL database (example: `lms_db`).
   - Import `sql/schema.sql` in your MySQL server.
   - (Optional) Import `tests/sample_data.sql` to add sample data.

2. **Configure database connection**  
   - Open `backend/db.php` and set your MySQL host, username, password, and database name.

3. **Run the project with PHP’s built-in server**  
   Open a terminal inside `DBMS PROJECT` and run:
   ```bash
   php -S localhost:8000
   ```
   Then open your browser at:  
   `http://localhost:8000/frontend/index.html`

   > You can also drop these files into **XAMPP** or **WAMP** `htdocs` folder and access via `http://localhost/DBMS%20PROJECT/frontend/index.html`

4. **Use the app**  
   - Add **Members** and **Books**.
   - **Borrow** a book (reduces `available_copies` by 1).
   - **Return** a book (increases `available_copies` by 1).
   - **Delete** any record using the delete buttons in each table row.

## Notes

- The API uses simple JSON responses with `{ success: boolean, message: string, data?: any }`.
- All endpoints use **prepared statements** to help prevent SQL injection.
- Input validation is basic and beginner-friendly.
- If you change folder names, update paths in `frontend/js/app.js` accordingly.
- This project is intentionally simple and ready for further development.
# DBMS-Project
# DBMS-Project
