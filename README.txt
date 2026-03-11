Employee Management System

Relational Database Prototype – MySQL & Python

1. Project Overview

This project presents a relational database solution developed to manage employee records within an organisation.

The system demonstrates:

Relational database design

Normalised schema implementation

Foreign key relationships

CRUD functionality (Create, Read, Update, Delete)

Analytical SQL queries for decision-making

Secure database connectivity using Python

The system was implemented using:

MySQL Server – Database backend

MySQL Workbench – Database management tool

Python 3.x – Application layer

VS Code – Development environment

2. Problem Statement

Organisations often manage employee records using spreadsheets or disconnected systems, which can result in:

Data redundancy

Inconsistent records

Limited reporting capabilities

Poor data integrity

Security risks

This project provides a structured relational database solution that ensures:

Data consistency

Referential integrity

Efficient data retrieval

Analytical reporting for managerial decision-making

 3. Database Design
Database Name:
EmployeeManagementDB

Tables Implemented:
1️. Department

DepartmentID (Primary Key)

DepartmentName

Location

2️. JobRole

JobRoleID (Primary Key)

RoleTitle

BaseSalary

3️. Employee

EmployeeID (Primary Key)

FirstName

LastName

Email

Phone

HireDate

DepartmentID (Foreign Key)

JobRoleID (Foreign Key)

4. PerformanceReview

ReviewID (Primary Key)

EmployeeID (Foreign Key)

ReviewDate

Score

Comments

The database follows normalisation principles to reduce redundancy and ensure data integrity.

4. System Architecture

The system follows a two-tier architecture:

Python Application (VS Code)
↓
MySQL Relational Database

Python acts as the application layer using the mysql-connector-python library to execute SQL queries securely.

5. Installation & Setup Instructions
Step 1 – Install MySQL

Install MySQL Server and MySQL Workbench.

Step 2 – Create Database

Execute the provided SQL script to:

Create database

Create tables

Insert sample data

Step 3 – Install Python Connector

Open terminal and run:

pip install mysql-connector-python

Step 4 – Configure Database Connection

In employee_app.py, update:

password="your_mysql_password"


Ensure the database name matches:

database="EmployeeManagementDB"

Step 5 – Run the Application

In VS Code terminal:

python employee_app.py

6. CRUD Functionality

The system successfully demonstrates:

Create

Adds new employees to the database.

Read

Retrieves employees with department and role information using JOIN queries.

Update

Modifies employee phone numbers.

Delete

Removes employees from the system.

All operations use parameterised SQL queries to prevent SQL injection.

7. Data Insights & Decision Support

The database supports analytical queries including:

Total employees per department

Average salary per department

Highest-paid role

Performance score analysis

These queries support managerial planning, budgeting, and workforce distribution decisions.

8. Data Protection & Security

The following measures were implemented:

Primary and foreign key constraints

Parameterised queries (SQL injection prevention)

Safe update mode in MySQL

Controlled database access using authentication

Normalised relational structure

These measures ensure ethical and secure data handling.

9. Future Improvements

User authentication system

Role-based access control

GUI interface

Web-based deployment

Salary calculation automation

Dashboard analytics

10. Learning Outcomes Demonstrated

LO1 – Design and implementation of relational database systems
LO2 – Evaluation and implementation of database technologies
LO3 – Professional communication of technical solutions

11. Conclusion

The Employee Management System demonstrates effective relational database design, practical CRUD implementation, and meaningful analytical capability.

The integration of Python and MySQL provides a scalable, secure, and structured solution suitable for small-to-medium organisational use.