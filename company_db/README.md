# SQL Company Database Project

 Overview

This project is a relational database system built using SQL as part of my learning journey in database design and management.
It simulates a real-world company structure with employees, branches, clients, and business operations.

The project was developed using **MySQL** and tested using **PopSQL** as the SQL editor.

---

Tools & Technologies

* MySQL
* PopSQL
* SQL (DDL, DML)
* Database Triggers

---

 Key Concepts Practiced

* Relational Database Design
* Table Creation and Relationships
* Primary Keys & Foreign Keys
* One-to-Many and Many-to-Many Relationships
* Normalization basics
* CRUD operations (Create, Read, Update, Delete)
* SQL Queries (Filtering, Sorting, Aggregation)
* Joins
* Database Triggers for automation and integrity

---

Database Structure

The database includes the following tables:

* `employee` / `employee2`
* `branch` / `branch2`
* `client` / `client2`
* `works_with` / `works_with2`
* `branch_supplier` / `branch_supplier2`

 Relationships:

* Employees belong to branches
* Employees can manage other employees (self-referencing relationship)
* Branches have managers
* Clients are assigned to branches
* Employees work with clients (many-to-many relationship)
* Branches have suppliers

---

 Features Implemented

* Fully normalized relational schema
* Foreign key constraints for data integrity
* Cascading delete rules (`ON DELETE CASCADE / SET NULL`)
* Self-referencing employee hierarchy
* Sample dataset insertion
* SQL queries for data analysis
* Trigger implementation for automated database actions

---

Triggers

Triggers were implemented to automate database behavior and ensure data consistency.
They execute automatically in response to database events such as INSERT, UPDATE, or DELETE.

---

 Example Queries Practiced

* Filtering employees by salary, branch, and gender
* Sorting results using ORDER BY
* Using BETWEEN, IN, and LIKE operators
* Aggregate queries
* Retrieving hierarchical employee data

---

 Learning Outcome

Through this project, I gained hands-on experience in:

* Designing relational databases from scratch
* Writing efficient SQL queries
* Understanding real-world database relationships
* Using PopSQL for query execution and testing
* Implementing triggers for automation

---

Future Improvements

* Add stored procedures
* Add indexing for performance optimization
* Build a frontend interface
* Connect database to a backend API

---

Author

Built as part of my SQL learning journey and database practice projects.
