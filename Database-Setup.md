This section guides you through setting up the Oracle database for the Vehicle Maintenance App. The app uses an Oracle database with Hibernate for persistence, and the backend includes tables, stored procedures, packages, sequences, triggers, and indexes to support the app’s functionality.

## Prerequisites

- **Oracle SQL Developer**: For running the backend scripts.
- **VPN Access**: Required to connect to the Oracle database server.
- Database credentials (username, password, host, port, SID).

## Steps to Set Up the Database

### Step 1: Connect to the Database

This step establishes a connection to the Oracle database server.

1. **Log in to the VPN**:
   - Use your VPN credentials to connect to the network hosting the Oracle database server.
2. **Open Oracle SQL Developer**:
   - Launch Oracle SQL Developer on your computer.
3. **Create a Database Connection**:
   - In Oracle SQL Developer, click the `+` icon in the `Connections` pane to add a new connection.
   - Enter your database credentials:
     - **Name**: A name for the connection (e.g., `VehicleMaintenanceDB`).
     - **Username**: Your database username.
     - **Password**: Your database password.
     - **Host**: The database server host.
     - **Port**: The database port (typically 1521 for Oracle).
     - **SID**: The database SID.
   - Click `Test Connection` to verify the details.
   - If successful, click `Connect` to establish the connection.

### Step 2: Run the SQL Scripts

The backend scripts are located in the `Backend Code` folder of the repository. This step sets up the database schema and logic by running the scripts in the correct order.

#### 2.1 Download or Locate the Scripts

1. **Navigate to the `Backend Code` Folder**:
   - In the repository, find the `Backend Code` folder.
   - The folder contains the following scripts:
     - `SequenceCreation.sql`
     - `TableCreation.sql`
     - `TriggerCreation.sql`
     - `IndexCreation.sql`
     - `PackageCreation.sql`
     - `ProcedureCreation.sql`
     - `StoredProc.sql`
2. **Download the Scripts (if needed)**:
   - Alternatively, download each script using the links below:
     - [Download SequenceCreation.sql](https://github.com/SladePunch/vehicle-maintenance-app/raw/main/Backend%20Code/SequenceCreation.sql)
     - [Download TableCreation.sql](https://github.com/SladePunch/vehicle-maintenance-app/raw/main/Backend%20Code/TableCreation.sql)
     - [Download TriggerCreation.sql](https://github.com/SladePunch/vehicle-maintenance-app/raw/main/Backend%20Code/TriggerCreation.sql)
     - [Download IndexCreation.sql](https://github.com/SladePunch/vehicle-maintenance-app/raw/main/Backend%20Code/IndexCreation.sql)
     - [Download PackageCreation.sql](https://github.com/SladePunch/vehicle-maintenance-app/raw/main/Backend%20Code/PackageCreation.sql)
     - [Download ProcedureCreation.sql](https://github.com/SladePunch/vehicle-maintenance-app/raw/main/Backend%20Code/ProcedureCreation.sql)
     - [Download StoredProc.sql](https://github.com/SladePunch/vehicle-maintenance-app/raw/main/Backend%20Code/StoredProc.sql)

#### 2.2 Execute the Scripts in Order

1. **Run `SequenceCreation.sql`**:
   - **Purpose**: Creates sequences for auto-incrementing IDs (e.g., `CUSTOMER_SEQ`, `VEHICLE_SEQ`).
   - Open the script in Oracle SQL Developer.
   - Click the `Run Script` button (F5) or execute the statements manually.
   - Verify no errors occur.
2. **Run `TableCreation.sql`**:
   - **Purpose**: Creates tables (`CUSTOMERS`, `VEHICLE`, `MECHANIC`, `SERVICERECORD`, `USERS`, etc.) with constraints, indexes, and sample data for testing.
   - Open and execute the script.
   - Check for errors.
3. **Run `TriggerCreation.sql`**:
   - **Purpose**: Creates triggers to auto-increment IDs using sequences (e.g., `CUSTOMERS_BI` trigger).
   - Open and execute the script.
   - Ensure no errors.
4. **Run `IndexCreation.sql`**:
   - **Purpose**: Creates indexes for uniqueness and performance (e.g., on `CUSTOMERS.EMAIL`, `VEHICLE.LICENSEPLATE`).
   - Open and execute the script.
   - Verify successful execution.
5. **Run `PackageCreation.sql`**:
   - **Purpose**: Defines PL/SQL packages like `CUSTOMER_PKG` (e.g., `Get_All_Customers`) and `SERVICERECORD_PKG` (e.g., `Get_Assigned_Tasks`).
   - Open and execute the script.
   - Check for errors.
6. **Run `ProcedureCreation.sql`**:
   - **Purpose**: Creates stored procedures for CRUD operations (e.g., `MANAGECUSTOMERS`, `MANAGEVEHICLES`).
   - Open and execute the script.
   - Ensure no errors.
7. **Run `StoredProc.sql`**:
   - **Purpose**: Implements additional procedures for dashboard features (e.g., `GetMostRequestedService`, `UpdateServiceStatus`).
   - Open and execute the script.
   - Verify successful execution.

### Step 3: Verify the Database

This step ensures that the database has been set up correctly and contains the necessary data for testing.

#### 3.1 Check Database Objects

1. **Verify Tables**:
   - In Oracle SQL Developer, expand the `Tables` node under your connection.
   - Confirm the following tables are present:
     - `CUSTOMERS`
     - `VEHICLE`
     - `MECHANIC`
     - `SERVICERECORD`
     - `USERS`
     - Additional tables like `ROLE`, `USERROLE`, etc., may also be present.
2. **Verify Sequences**:
   - Expand the `Sequences` node.
   - Confirm sequences like `CUSTOMER_SEQ`, `VEHICLE_SEQ`, etc., are created.
3. **Verify Triggers**:
   - Expand the `Triggers` node.
   - Confirm triggers like `CUSTOMERS_BI`, `VEHICLE_BI`, etc., are present.
4. **Verify Indexes**:
   - Expand the `Indexes` node.
   - Confirm indexes on columns like `CUSTOMERS.EMAIL`, `VEHICLE.LICENSEPLATE`, etc., are created.
5. **Verify Packages and Procedures**:
   - Expand the `Packages` and `Procedures` nodes.
   - Confirm packages like `CUSTOMER_PKG` and `SERVICERECORD_PKG`, and procedures like `MANAGECUSTOMERS`, `GetAssignedTasks`, etc., are present.

#### 3.2 Verify Sample Data

1. **Check for Sample Data**:
   - Run queries to verify that sample data exists in the tables.
   - Example: Check the `CUSTOMERS` table:
     ```sql
     SELECT * FROM CUSTOMERS;
Confirm that sample customers are present (as inserted by TableCreation.sql).
Verify Vehicle Data:
Query the VEHICLE table:
sql

Copy
SELECT * FROM VEHICLE;
Ensure vehicles are present and linked to customers via OWNERID.
3.3 Ensure Test Users Are Present
Query the USERS Table:
Run the following query to check for test users:
sql

Copy
SELECT * FROM USERS;
Verify Usernames:
Ensure the following users are present:
john_admin (Admin user)
jane (Mechanic user)
alice (Mechanic user)
bob_mech (Mechanic user)
Check User Roles:
Query the ROLE and USERROLE tables (if applicable) to confirm roles:
sql

Copy
SELECT u.USERNAME, r.ROLE_NAME 
FROM USERS u 
JOIN USERROLE ur ON u.USERID = ur.USERID 
JOIN ROLE r ON ur.ROLEID = r.ROLEID;
Verify that john_admin has the Admin role, and jane, alice, and bob_mech have the Employee role.
Step 4: Update Hibernate Configuration
This step configures the application to connect to the database using Hibernate.

4.1 Locate the Hibernate Configuration File
Navigate to the File:
In the project directory, go to src/main/resources/.
Find the hibernate.cfg.xml file.
Open the File:
Open hibernate.cfg.xml in a text editor or within Eclipse (right-click and select Open With > Text Editor).
4.2 Update Database Connection Details
Edit the Connection Properties:
Locate the following properties in hibernate.cfg.xml:
xml

Copy
<property name="hibernate.connection.url">jdbc:oracle:thin:@<host>:<port>:<sid></property>
<property name="hibernate.connection.username">your-username</property>
<property name="hibernate.connection.password">your-password</property>
Replace Placeholder Values:
Replace the placeholders with your actual database details:
<host>: The database server hostname (e.g., localhost or an IP address).
<port>: The database port (e.g., 1521).
<sid>: The database SID (e.g., orcl).
your-username: Your database username.
your-password: Your database password.
Example after replacement:
xml

Copy
<property name="hibernate.connection.url">jdbc:oracle:thin:@localhost:1521:orcl</property>
<property name="hibernate.connection.username">myuser</property>
<property name="hibernate.connection.password">mypassword</property>
Save the File:
Save the changes to hibernate.cfg.xml.
4.3 Verify Hibernate Mappings
Check Entity Classes:
Navigate to src/main/java/com/vehiclemaintenance/model/ (or wherever your entity classes are stored).
Open the entity classes (e.g., Customer.java, Vehicle.java, ServiceRecord.java, User.java).
Compare with Database Schema:
Ensure the fields in each entity class match the column names in the corresponding database tables.
Example for Customer.java:
The CUSTOMERS table has columns: CUSTOMERID, NAME, EMAIL, PHONE.
Customer.java should have fields like:
java

Copy
private Long customerId;
private String name;
private String email;
private String phone;
Ensure annotations (e.g., @Column) map correctly to the column names.
Check Other Entities:
Repeat for other entities:
Vehicle.java should map to VEHICLE (columns: VEHICLEID, MAKE, MODEL, YEAR, LICENSEPLATE, OWNERID).
ServiceRecord.java should map to SERVICERECORD (columns: SERVICEID, VEHICLEID, SERVICEDATE, DESCRIPTION, MECHANICID, STATUS).
User.java should map to USERS (columns: USERID, USERNAME, PASSWORD, EMAIL, ROLEID).
Fix Any Mismatches:
If there are discrepancies (e.g., a field name doesn’t match a column name), update the entity class or use Hibernate annotations to map correctly (e.g., @Column(name="LICENSEPLATE")).