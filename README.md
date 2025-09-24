# Clinic Booking System Database (MySQL)

This project implements a **Clinic Booking System** using **MySQL**.  
It manages patients, doctors, and appointments.  

The schema demonstrates **relational database design**, including primary keys, foreign keys, constraints, and relationships.

---

## 📦 Project Files
- `clinic_booking_schema.sql` → Contains the database schema with tables, keys, and constraints.
- `README.md` → Instructions for setting up and running the database.

---

## 🚀 How to Run

1. Install MySQL
Make sure you have **MySQL Server** installed:
- [Download MySQL](https://dev.mysql.com/downloads/mysql/)
- Or use Docker:
```bash
docker run --name mysql-clinic -e MYSQL_ROOT_PASSWORD=root -p 3306:3306 -d mysql:latest

2. Log into MySQL
mysql -u root -p


Enter your MySQL root password.

3. Run the Schema

Inside the MySQL shell, execute:

SOURCE clinic_booking_schema.sql;


This will:

Create the database clinic_db

Create all tables and relationships

Set constraints, indexes, and default values

4. Verify Installation

Switch to the database:

USE clinic_db;
SHOW TABLES;


You should see tables like patients, doctors, and appointments.

5. (Optional) Insert Sample Data

Add demo data in patients, doctors, and appointments tables.