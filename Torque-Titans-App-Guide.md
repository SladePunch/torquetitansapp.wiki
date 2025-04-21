# Vehicle Maintenance App Guide

## Overview

The Vehicle Maintenance App is a JavaFX-based application designed to manage vehicle maintenance services for customers. It provides two main dashboards:

- **Admin Dashboard**: Allows administrators to manage customers, vehicles, and service records, assign mechanics to jobs, and view service statistics.
- **Mechanic Dashboard**: Allows mechanics to view their assigned tasks, mark tasks as ongoing or complete, and review completed tasks.

The application uses Hibernate for database operations with an Oracle database backend, JavaFX for the UI, and CSS for styling. It includes role-based access control, with separate dashboards for admins and mechanics.

---

## Features

- **Admin Dashboard**:
  - View current jobs and recently completed services.
  - Manage customers (add, edit, delete).
  - Manage vehicles for each customer (add, edit, delete).
  - Assign mechanics to vehicles for service tasks.
  - Search customers by name, email, or phone.
  - View detailed service history for each vehicle.
- **Mechanic Dashboard**:
  - View pending and ongoing tasks assigned to the mechanic.
  - Mark tasks as ongoing or complete.
  - View completed tasks.
- **Styling**:
  - Consistent, modern UI with a blue gradient theme.
  - Color-coded buttons for different actions (e.g., green for login, red for logout, teal for refresh).
  - Responsive tables and interactive elements with hover and press effects.
- **Validation**:
  - Input validation for adding/editing customers and vehicles (e.g., email format, phone number digits, vehicle year).

---

## Prerequisites

Before setting up the application, ensure you have the following:

- **Java Development Kit (JDK)**: JDK 17 or later.
- **Eclipse IDE**: Configured with JavaFX support.
- **JavaFX SDK**: Added as a modulepath in Eclipse.
- **Oracle SQL Developer**: For running the backend database scripts.
- **VPN Access**: Required to connect to the Oracle database server.
- **Dependencies**: Libraries for Hibernate, Oracle JDBC, and other dependencies (located in the `lib` folder).
- **Git**: To clone the repository.

---

## Setup Instructions

### 1. Clone the Repository

Clone the repository to your local machine:

```bash
git clone <repository-url>