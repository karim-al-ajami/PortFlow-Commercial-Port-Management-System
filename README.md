PortFlow – Commercial Port Management System
Project Type: Web Application
Technologies: PHP, MySQL, HTML, CSS, JavaScript
Development Environment: XAMPP

Project Overview
PortFlow is a web-based Commercial Port Management System designed to help organize and manage essential port operations. The system provides a centralized platform for managing ships, cargo, containers, warehouses, employees, invoices, and payments.

The main goal of PortFlow is to improve the organization of port activities, simplify information management, and provide an accessible dashboard for monitoring port operations.

Main Features
User login and logout.
Administrator dashboard.
Dashboard summary cards.
View the latest registered ships.
Register new ships.
View and manage ship information.
MySQL database structure for different port management modules.
Responsive interface for easier navigation.
System Modules
The database is designed to support the following modules:

Ship Management: Store vessel information, arrival dates, departure dates, and status.
Cargo Management: Organize cargo details, weight, origin, destination, and status.
Container Management: Store container numbers, sizes, types, locations, and statuses.
Warehouse Management: Manage warehouse capacity and occupancy.
Employee Management: Store employee information, job titles, and departments.
Invoice Management: Organize invoices, amounts, due dates, and payment status.
Payment Management: Maintain payment-related records.
Note: The current prototype provides the initial dashboard, authentication, and ship management foundation. The remaining operational modules are represented in the database structure and can be completed in future development.

Technologies Used
Backend: PHP 8.1+
Database: MySQL 5.7+ / MariaDB
Frontend: HTML5, CSS3, JavaScript
Interface: Bootstrap
Database Connection: PDO
Local Server: XAMPP
Project Structure
PortFlow/
│
├── assets/
│   ├── css/
│   └── js/
│
├── auth/
│   └── login.php
│
├── config/
│   └── database.php
│
├── dashboard/
│   └── index.php
│
├── database/
│   └── portflow.sql
│
├── includes/
│   ├── auth.php
│   ├── header.php
│   ├── sidebar.php
│   └── footer.php
│
├── ships/
│   └── index.php
│
├── setup.php
├── index.php
└── README.md
Installation and Setup
Follow these steps to run PortFlow locally:

Install XAMPP.

Open the XAMPP Control Panel.

Start Apache and MySQL.

Copy the PortFlow folder into:

C:\xampp\htdocs\

Open phpMyAdmin:

http://localhost/phpmyadmin

Import the SQL file:

database/portflow.sql

Open config/database.php and verify the database connection settings.

Default XAMPP settings:

Host: localhost
Database: portflow
Username: root
Password: Empty
Open the setup page once:

http://localhost/PortFlow/setup.php

Access the application:

http://localhost/PortFlow/

Demo Administrator Account
Use the following credentials to access the application:

Email: admin@portflow.local
Password: PortFlow@123
For security reasons, change the demo password before deployment and remove or restrict access to setup.php after creating the administrator account.

Future Improvements
Future versions of PortFlow can include:

Complete CRUD operations for all management modules.
Role-based access control for administrators, managers, and operators.
Advanced search and filtering.
Reports and data export.
Audit logs and activity tracking.
Improved validation and security.
Automated testing.
Project Purpose
PortFlow is an academic web application project that demonstrates how information technology can support the management and organization of commercial port operations.

The project provides an initial foundation that can be extended with additional features and modules.

PortFlow – Commercial Port Management System
