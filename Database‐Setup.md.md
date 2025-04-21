
#### **`Database-Setup.md`**

This new page will contain the detailed steps for setting up the backend using the `.sql` files in the `Backend Code` folder. It’s based on the structure we discussed previously, tailored to your repository.

```markdown
# Database Setup

This section guides you through setting up the Oracle database for the Vehicle Maintenance App. The app uses an Oracle database with Hibernate for persistence, and the backend includes tables, stored procedures, packages, sequences, triggers, and indexes to support the app’s functionality.

## Prerequisites

- **Oracle SQL Developer**: For running the backend scripts.
- **VPN Access**: Required to connect to the Oracle database server.
- Database credentials (username, password, host, port, SID).

## Steps to Set Up the Database

1. **Connect to the Database**:
   - Log in to the VPN using your credentials.
   - Open Oracle SQL Developer and connect to the database using your credentials.

2. **Run the SQL Scripts**:
   The backend scripts are located in the `Backend Code` folder of the repository. Run them in the order listed to ensure dependencies are handled correctly (e.g., sequences before triggers, tables before procedures).

   - **`SequenceCreation.sql`**: Creates sequences for auto-incrementing IDs.
     - Purpose: Defines sequences like `CUSTOMER_SEQ`, `VEHICLE_SEQ`, etc., to generate unique IDs for each table.
     - [Download SequenceCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/SequenceCreation.sql)
   - **`TableCreation.sql`**: Creates the database tables and populates them with sample data.
     - Purpose: Sets up tables like `CUSTOMERS`, `VEHICLE`, `MECHANIC`, `SERVICERECORD`, `USERS`, etc., with constraints, indexes, and initial data for testing.
     - [Download TableCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/TableCreation.sql)
   - **`TriggerCreation.sql`**: Creates triggers to auto-increment IDs using sequences.
     - Purpose: Ensures that IDs are automatically generated when inserting new records (e.g., `CUSTOMERS_BI` trigger).
     - [Download TriggerCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/TriggerCreation.sql)
   - **`IndexCreation.sql`**: Creates indexes to enforce uniqueness and improve query performance.
     - Purpose: Adds unique indexes for primary keys and constraints (e.g., `CUSTOMERS.EMAIL`, `VEHICLE.LICENSEPLATE`).
     - [Download IndexCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/IndexCreation.sql)
   - **`PackageCreation.sql`**: Defines PL/SQL packages for grouped procedures.
     - Purpose: Includes `CUSTOMER_PKG` (e.g., `Get_All_Customers`) and `SERVICERECORD_PKG` (e.g., `Get_Assigned_Tasks`, `Get_Recent_Services`).
     - [Download PackageCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/PackageCreation.sql)
   - **`ProcedureCreation.sql`**: Creates stored procedures for CRUD operations.
     - Purpose: Includes procedures like `MANAGECUSTOMERS`, `MANAGEVEHICLES`, `MANAGESERVICERECORD`, etc., used by the app for managing data.
     - [Download ProcedureCreation.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/ProcedureCreation.sql)
   - **`StoredProc.sql`**: Implements additional stored procedures for specific functionality.
     - Purpose: Includes procedures like `GetAssignedTasks`, `GetMostRequestedService`, `GetTotalServicesCompleted`, and `UpdateServiceStatus`, used for dashboard features.
     - [Download StoredProc.sql](https://github.com/<username>/vehicle-maintenance-app/raw/main/Backend%20Code/StoredProc.sql)

3. **Verify the Database**:
   - Confirm that all tables, sequences, triggers, indexes, packages, and procedures have been created.
   - Check the sample data in tables like `USERS`, `CUSTOMERS`, `VEHICLE`, and `SERVICERECORD` to ensure it matches the test scenarios in [Testing Instructions](Testing-Instructions).
   - Example: Run `SELECT * FROM USERS;` to verify test users (`john_admin`, `jane_mech`, etc.) are present.

4. **Update Hibernate Configuration**:
   - In `src/main/resources/hibernate.cfg.xml`, update the database connection details:
     ```xml
     <property name="hibernate.connection.url">jdbc:oracle:thin:@<host>:<port>:<sid></property>
     <property name="hibernate.connection.username">your-username</property>
     <property name="hibernate.connection.password">your-password</property>