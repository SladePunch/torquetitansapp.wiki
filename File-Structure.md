This page provides a breakdown of the Vehicle Maintenance App repository, highlighting the key directories and files. This structure helps developers understand the organization of the codebase and locate the necessary components for development, setup, and maintenance.

## Repository Overview

The repository (`vehicle-maintenance-app/`) contains the JavaFX frontend, Hibernate configuration for database interaction, and the backend SQL scripts for setting up the Oracle database.

- **`README.md`**: Project overview, setup instructions, and links to the wiki for detailed documentation.
- **`pom.xml`**: (If using Maven) Configuration file with dependencies for Hibernate, Oracle JDBC, and JavaFX. If not using Maven, dependencies are managed via the `lib` folder.
- **`.gitignore`**: Ignores build artifacts (e.g., `target/` if using Maven), IDE files (e.g., `.idea/`), and sensitive files (e.g., `hibernate.cfg.xml` with credentials).

## Source Code (`src/`)

- **`src/main/java/com/vehiclemaintenance/`**:
  - **`Main.java`**: Entry point for the JavaFX application, launches the login screen.
  - **`controller/`**:
    - **`AdminDashboardController.java`**: Manages the Admin Dashboard UI, including customer/vehicle management, mechanic assignment, and statistics.
    - **`MechanicDashboardController.java`**: Manages the Mechanic Dashboard UI, including task viewing and status updates.
    - **`LoginController.java`**: (Not explicitly mentioned but implied) Handles user authentication.
  - **`model/`** (Implied by Hibernate usage):
    - **`Customer.java`**: Hibernate entity mapping to the `CUSTOMERS` table.
    - **`Vehicle.java`**: Maps to the `VEHICLE` table.
    - **`Mechanic.java`**: Maps to the `MECHANIC` table.
    - **`ServiceRecord.java`**: Maps to the `SERVICERECORD` table.
    - **`User.java`**: Maps to the `USERS` table for authentication.
  - **`dao/`** (Implied by Hibernate usage):
    - **`CustomerDAO.java`**: Interacts with the database for customer operations (calls `MANAGECUSTOMERS` procedure).
    - **`VehicleDAO.java`**: Handles vehicle operations (calls `MANAGEVEHICLES`).
    - **`ServiceRecordDAO.java`**: Manages service records (calls `MANAGESERVICERECORD`, `SERVICERECORD_PKG` procedures).
    - **`MechanicDAO.java`**: Manages mechanics (calls `MANAGEMECHANICS`).
    - **`UserDAO.java`**: Handles user authentication by querying the `USERS` table.

- **`src/main/resources/`**:
  - **`hibernate.cfg.xml`**: Hibernate configuration file (update with your database credentials as described in [Database Setup](Database-Setup)).
  - **`fxml/`**:
    - **`login.fxml`**: (Implied) UI layout for the login screen.
    - **`admin_dashboard.fxml`**: UI layout for the Admin Dashboard (tables for customers, vehicles, jobs, etc.).
    - **`mechanic_dashboard.fxml`**: UI layout for the Mechanic Dashboard (tables for tasks).
  - **`styles.css`**: Styles for the JavaFX UI (e.g., table formatting, button hover effects).
  - **`images/`** (if present): Icons or images used in the UI (e.g., app logo).

## Dependencies (`lib/`)

- Folder containing dependencies (e.g., Hibernate, Oracle JDBC).
- Added to the project classpath in Eclipse as described in [Setup Instructions](Setup-Instructions).

## Backend Scripts (`Backend Code/`)

This folder contains the SQL scripts required to set up the Oracle database. Refer to the [Database Setup](Database-Setup) page for instructions on running these scripts.

- **`SequenceCreation.sql`**: Creates sequences for auto-incrementing IDs (e.g., `CUSTOMER_SEQ`, `VEHICLE_SEQ`).
- **`TableCreation.sql`**: Creates tables (`CUSTOMERS`, `VEHICLE`, `MECHANIC`, `SERVICERECORD`, `USERS`, etc.) with constraints and sample data.
- **`TriggerCreation.sql`**: Creates triggers to auto-increment IDs using sequences (e.g., `CUSTOMERS_BI`).
- **`IndexCreation.sql`**: Creates indexes for uniqueness and performance (e.g., on `CUSTOMERS.EMAIL`, `VEHICLE.LICENSEPLATE`).
- **`PackageCreation.sql`**: Defines PL/SQL packages like `CUSTOMER_PKG` (e.g., `Get_All_Customers`) and `SERVICERECORD_PKG` (e.g., `Get_Assigned_Tasks`).
- **`ProcedureCreation.sql`**: Creates stored procedures for CRUD operations (e.g., `MANAGECUSTOMERS`, `MANAGEVEHICLES`).
- **`StoredProc.sql`**: Implements additional procedures for dashboard features (e.g., `GetMostRequestedService`, `UpdateServiceStatus`).

## Notes

- The `Backend Code` folder is a recent addition to the repository, centralizing all backend scripts.
- If you need to modify the database schema or procedures, update the scripts in the `Backend Code` folder and re-run them as described in [Database Setup](Database-Setup).
- Ensure that the Hibernate mappings in the `model/` classes align with the database schema defined in `TableCreation.sql`. For example, the `Customer.java` class should map the `NAME` column, which may need to be split into `FirstName` and `LastName` on the frontend.