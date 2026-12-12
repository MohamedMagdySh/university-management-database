# University Management Database 

A university database project covering the full path from design to application: ER diagram, relational schema, SQL implementation and a Python GUI.

## Contents

- **ER diagram** and **relational schema**
- **SQL script:** tables, constraints, sample data and join queries
- **Student management GUI:** add students and view them in a table
- **Login GUI:** a separate OOP login form connected to MySQL

## Database Design

| Table | Description |
|---|---|
| `program` | Academic programs and their managers |
| `students` | Student details and program |
| `instractor` | Instructors, salaries and program |
| `courses` | Courses, credit points and program |
| `takes` | Student enrollments, semester, mark and grade |
| `gives` | Which instructor teaches which course |

### ER Diagram

![ER Diagram](project db elhosany/Database +ER Diagram+ralational schema+DDL/ER Diagram project collage.svg)

### Relational Schema

![Relational Schema](project db elhosany/Database +ER Diagram+ralational schema+DDL/ralational schema.svg)

## Tech Stack

MySQL 8, Python 3, Tkinter, mysql-connector-python

## Getting Started

1. Install the requirements:
   ```bash
   pip install -r requirements.txt
   ```
2. Create the databases in the MySQL client:
   ```sql
   CREATE DATABASE elhosanydb;
   USE elhosanydb;
   SOURCE database/university.sql;
   SOURCE database/login.sql;
   ```
3. Set your MySQL password (the apps connect as `root` on `localhost`):
   ```bash
   # Windows PowerShell
   $env:DB_PASSWORD="your_password"
   # Linux / macOS
   export DB_PASSWORD="your_password"
   ```
4. Run an app:
   ```bash
   python gui/students/student_app.py
   python gui/login/login.py
   ```

## Project Structure

```
├── database/        # SQL scripts and diagrams
├── gui/
│   ├── login/       # Login form
│   └── students/    # Student management app
└── requirements.txt
```
