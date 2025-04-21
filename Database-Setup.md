# Database Setup

This section guides you through setting up the Oracle database for the Vehicle Maintenance App. The app uses an Oracle database with Hibernate for persistence, and the backend includes tables, stored procedures, packages, sequences, triggers, and indexes to support the app’s functionality.

## Prerequisites

- **Oracle SQL Developer**: For running the backend scripts.
- **VPN Access**: Required to connect to the Oracle database server.
- Database credentials (username, password, host, port, SID).

## Steps to Set Up the Database

### 1. Connect to the Database

1. **Log in to the VPN**:
   - Use your VPN credentials to connect to the network hosting the Oracle database server.
2. **Open Oracle SQL Developer**:
   - Launch Oracle SQL Developer.
3. **Create a Database Connection**:
   - Click the `+` icon to add a new connection.
   - Enter your database credentials (username, password, host, port, SID).
   - Test the connection and click `Connect` to establish the connection.

### 2. Run the SQL Scripts

The backend scripts are located in the `Backend Code` folder of the repository. Run them in the order listed to ensure dependencies are handled correctly (e.g., sequences before triggers, tables before procedures).

- **`SequenceCreation.sql`**: Creates sequences for auto-incrementing IDs.
  - **Purpose**: Defines sequences like `CUSTOMER_SEQ`, `VEHICLE_SEQ`, etc., to generate unique IDs for each table.
  - [Download SequenceCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/SequenceCreation.sql)
- **`TableCreation.sql`**: Creates the database tables and populates them with sample data.
  - **Purpose**: Sets up tables like `CUSTOMERS`, `VEHICLE`, `MECHANIC`, `SERVICERECORD`, `USERS`, etc., with constraints, indexes, and initial data for testing.
  - [Download TableCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/TableCreation.sql)
- **`TriggerCreation.sql`**: Creates triggers to auto-increment IDs using sequences.
  - **Purpose**: Ensures that IDs are automatically generated when inserting new records (e.g., `CUSTOMERS_BI` trigger).
  - [Download TriggerCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/TriggerCreation.sql)
- **`IndexCreation.sql`**: Creates indexes to enforce uniqueness and improve query performance.
  - **Purpose**: Adds unique indexes for primary keys and constraints (e.g., `CUSTOMERS.EMAIL`, `VEHICLE.LICENSEPLATE`).
  - [Download IndexCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/IndexCreation.sql)
- **`PackageCreation.sql`**: Defines PL/SQL packages for grouped procedures.
  - **Purpose**: Includes `CUSTOMER_PKG` (e.g., `Get_All_Customers`) and `SERVICERECORD_PKG` (e.g., `Get_Assigned_Tasks`, `Get_Recent_Services`).
  - [Download PackageCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/PackageCreation.sql)
- **`ProcedureCreation.sql`**: Creates stored procedures for CRUD operations.
  - **Purpose**: Includes procedures like `MANAGECUSTOMERS`, `MANAGEVEHICLES`, `MANAGESERVICERECORD`, etc., used by the app for managing data.
  - [Download ProcedureCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/ProcedureCreation.sql)
- **`StoredProc.sql`**: Implements additional stored procedures for specific functionality.
  - **Purpose**: Includes procedures like `GetAssignedTasks`, `GetMostRequestedService`, `GetTotalServicesCompleted`, and `UpdateServiceStatus`, used for dashboard features.
  - [Download StoredProc.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/StoredProc.sql)

#### Running the Scripts

1. **Open Each Script in Oracle SQL Developer**:
   - Download each script using the links above or navigate to the `Backend Code` folder in the repository.
   - Open each `.sql` file in Oracle SQL Developer.
2. **Execute the Scripts in Order**:
   - Run each script by clicking the `Run Script` (F5) button or executing the statements manually.
   - Ensure there are no errors during execution.
3. **Verify Execution**:
   - After running each script, check that the corresponding database objects are created (e.g., sequences, tables, triggers).

### 3. Verify the Database

1. **Check Database Objects**:
   - Confirm that all tables, sequences, triggers, indexes, packages, and procedures have been created.
   - Use the `Connections` pane in Oracle SQL Developer to browse the schema.
2. **Verify Sample Data**:
   - Check the sample data in tables like `USERS`, `CUSTOMERS`, `VEHICLE`, and `SERVICERECORD` to ensure it matches the test scenarios in [Testing Instructions](Testing-Instructions).
   - Example: Run the following query to verify test users:
     ```sql
     SELECT * FROM USERS;