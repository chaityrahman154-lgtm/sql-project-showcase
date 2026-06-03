# 🎓 UniPortal — University Management System

A full-stack web application that simulates the digital backbone of a university — where students enroll in courses, teachers submit grades, and academic data flows through a properly normalized relational database. Built as a course project for **CSE 370 — Database Management Systems** at BRAC University.

## ✨ Project Overview

Universities manage enormous amounts of interconnected data: students, teachers, courses, enrollments, grades, clubs, advising records, and study resources. Keeping all of that consistent, queryable, and free of anomalies is a database design problem.

This project solves it end-to-end: a **MySQL relational schema** with normalized tables, **PHP server-side logic** that handles sessions and SQL queries, and a styled interface for two distinct user roles — Student and Teacher. The goal wasn't just to make something that works, but to make something that would hold up under real data relationships without redundancy or update anomalies.

## 🖥️ Features by Role

### Student Portal
- 🔐 **Login / Session Management** — Secure authentication with PHP sessions (`index.php`, `logout.php`)
- 📋 **Dashboard** — Personalized view of enrolled courses and academic standing
- 📝 **Course Enrollment** — Browse and enroll in available courses (`enroll.php`)
- 📊 **Result Viewer** — View grades and academic history (`result.php`)
- 📚 **Resources** — Access teacher-uploaded study materials (`resources.php`)
- 🏛️ **Clubs** — Browse and join student clubs (`clubs.php`)
- 💬 **Feedback** — Submit feedback on courses and instructors (`feedback.php`)
- 🗓️ **Advising** — Academic advising records and course recommendations (`advising.php`)

### Teacher Portal
- 📋 **Teacher Dashboard** — Overview of assigned courses and student roster
- ✅ **Grade Submission** — Submit and update student grades (`submit_grade.php`)
- 📤 **Resource Upload** — Upload documents and materials for students (`upload_resource.php`)
- 👤 **Teacher Profile** — View and manage professional profile (`teacher_profile.php`)

## 🗄️ Database Design Highlights

- **Entity-Relationship modeling** — Students, Teachers, Courses, Enrollments, Clubs, Resources, and Feedback as distinct normalized entities
- **Normalization through 3NF** — Eliminating redundancy and update anomalies across all tables
- **Foreign key constraints** — Enforcing relational integrity (a grade cannot exist without a valid enrollment)
- **Parameterized SQL queries** — Preventing SQL injection through prepared statements in PHP
- **JOIN operations** — Fetching student grade histories, course rosters, and advising records across multiple related tables

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | PHP 8.x |
| Database | MySQL (relational, normalized) |
| Frontend | HTML5 + CSS3 |
| Server | Apache / XAMPP |

## 🚀 Getting Started

1. Install [XAMPP](https://www.apachefriends.org/) and start Apache + MySQL.
2. Import the database schema via phpMyAdmin.
3. Configure `db.php`:
```php
$host = 'localhost';
$user = 'root';
$password = '';
$database = 'uniportal';
```
4. Place the project folder in your `htdocs` directory.
5. Visit `http://localhost/sql-project-showcase/` in your browser.
