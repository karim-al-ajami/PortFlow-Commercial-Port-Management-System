# PortFlow – Commercial Port Management System

**Project Type:** Web Application  
**Technologies:** PHP, MySQL, HTML, CSS, JavaScript  
**Development Environment:** XAMPP

## Project Overview

PortFlow is a web-based Commercial Port Management System designed to organize and manage essential port operations.

The system provides a centralized platform for managing ships and storing important port-related information. Its main goal is to simplify port operations, improve data organization, and provide an accessible interface for monitoring activities.

## Main Features

- User login and logout.
- Administrator dashboard.
- Dashboard summary cards.
- View registered ships.
- Register new ships.
- View and manage ship information.
- MySQL database integration.
- Organized navigation interface.

## System Modules

The project database is designed to support different port management modules:

### 1. Ship Management
- Store ship information.
- Record arrival and departure dates.
- Track ship status.

### 2. Cargo Management
- Store cargo details.
- Record cargo weight, origin, and destination.
- Track cargo status.

### 3. Container Management
- Store container numbers and types.
- Manage container sizes and locations.
- Track container availability.

### 4. Warehouse Management
- Store warehouse information.
- Monitor warehouse capacity and occupancy.

### 5. Employee Management
- Store employee information.
- Organize job titles and departments.

### 6. Invoice Management
- Store invoice details.
- Track amounts, due dates, and payment status.

### 7. Payment Management
- Maintain payment records.
- Track payment information.

**Note:** The current prototype provides the initial dashboard, authentication, and ship management foundation. Other modules are planned extensions and are not necessarily fully implemented.

## Technologies Used

- **Backend:** PHP
- **Database:** MySQL
- **Frontend:** HTML5, CSS3, JavaScript
- **Local Server:** XAMPP
- **Database Management:** phpMyAdmin

## Project Structure

```text
PortFlow/
│
├── assets/
│   ├── css/
│   └── js/
│
├── auth/
│
├── config/
│
├── dashboard/
│
├── database/
│   └── portflow.sql
│
├── includes/
│
├── ships/
│
├── setup.php
├── index.php
└── README.md
```

## Installation and Setup

Follow these steps to run PortFlow locally:

1. Install [XAMPP](https://www.apachefriends.org/).
2. Open the XAMPP Control Panel.
3. Start Apache and MySQL.
4. Copy the `PortFlow` project folder into:

   `C:\xampp\htdocs\`

5. Open phpMyAdmin:

   `http://localhost/phpmyadmin`

6. Import the SQL database file:

   `database/portflow.sql`

7. Open the database configuration file:

   `config/database.php`

8. Verify the database connection settings.

   Default XAMPP settings:

   - **Host:** localhost
   - **Database:** portflow
   - **Username:** root
   - **Password:** Empty

9. If required, run the setup page once:

   `http://localhost/PortFlow/setup.php`

10. Open the application:

    `http://localhost/PortFlow/`

## Demo Administrator Account

If the demo administrator account is configured in the project, use:

- **Email:** admin@portflow.local
- **Password:** PortFlow@123

Change the demo password before deployment. Remove or restrict access to `setup.php` after initial setup.

## Future Improvements

Future versions of PortFlow can include:

- Complete management operations for all modules.
- Role-based access control.
- Advanced search and filtering.
- Reports and data export.
- Activity tracking and audit logs.
- Improved security and validation.
- Automated testing.

## Project Purpose

PortFlow is an academic web application project that demonstrates how information technology can support the organization and management of commercial port operations.

The project provides an initial foundation that can be extended with additional features and modules.

## Author

**PortFlow – Commercial Port Management System**
