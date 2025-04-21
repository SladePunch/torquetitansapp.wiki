This section guides you through setting up the Oracle database for the Vehicle Maintenance App. The app uses an Oracle database with Hibernate for persistence, and the backend includes tables, stored procedures, packages, sequences, triggers, and indexes to support the app’s functionality.

## Prerequisites

- **Oracle SQL Developer**: For running the backend scripts.
- **VPN Access**: Required to connect to the Oracle database server.
- Database credentials (username, password, host, port, SID).

## Setup Steps Breakdown

### Step 1: Connect to the Database

This step establishes a connection to the Oracle database server using Oracle SQL Developer.

#### 1.1 Log in to the VPN

1. **Open Your VPN Client**:
   - Launch the VPN software provided by your organization (e.g., Cisco AnyConnect, OpenVPN).
2. **Enter VPN Credentials**:
   - Input your VPN username and password.
   - Connect to the network hosting the Oracle database server.
3. **Verify VPN Connection**:
   - Ensure the VPN status shows as connected.
   - Test network access by pinging the database server (if allowed) or confirming you can access other network resources.

#### 1.2 Open Oracle SQL Developer

1. **Launch the Application**:
   - Open Oracle SQL Developer on your computer.
   - If not installed, download it from the Oracle website and install it.
2. **Ensure Compatibility**:
   - Confirm you have a compatible version of Oracle SQL Developer (e.g., version 21.4 or later) to avoid connection issues.

#### 1.3 Create a Database Connection

1. **Add a New Connection**:
   - In Oracle SQL Developer, locate the `Connections` pane on the left.
   - Click the `+` icon to add a new connection.
2. **Enter Connection Details**:
   - Fill in the connection information:
     - **Name**: A name for the connection (e.g., `VehicleMaintenanceDB`).
     - **Username**: Your database username (provided by your database administrator).
     - **Password**: Your database password.
     - **Connection Type**: Select `Basic`.
     - **Host**: The database server hostname (e.g., `dbserver.example.com`).
     - **Port**: The database port (typically `1521` for Oracle).
     - **SID**: The database SID (e.g., `orcl`).
3. **Test the Connection**:
   - Click the `Test Connection` button.
   - Ensure the status shows `Success`. If it fails, double-check your credentials, VPN connection, and network settings.
4. **Save and Connect**:
   - Click `Save` to store the connection.
   - Click `Connect` to establish the connection to the database.
   - Verify that the connection appears in the `Connections` pane and you can expand it to see database objects (e.g., tables, schemas).

### Step 2: Run the SQL Scripts

The backend scripts are located in the `Backend Code` folder of the repository. This step sets up the database schema and logic by running the scripts in the correct order to handle dependencies (e.g., sequences before triggers, tables before procedures).

#### 2.1 Download or Locate the Scripts

1. **Navigate to the** `Backend Code` **Folder**:
   - Open your local clone of the repository.
   - Go to the `Backend Code` folder.
   - Confirm the following scripts are present:
     - `SequenceCreation.sql`
     - `TableCreation.sql`
     - `TriggerCreation.sql`
     - `IndexCreation.sql`
     - `PackageCreation.sql`
     - `ProcedureCreation.sql`
     - `StoredProc.sql`
2. **Download the Scripts (if needed)**:
   - If you don’t have a local copy of the repository, download the scripts directly from the repository:
     - Download SequenceCreation.sql
     - Download TableCreation.sql
     - Download TriggerCreation.sql
     - Download IndexCreation.sql
     - Download PackageCreation.sql
     - Download ProcedureCreation.sql
     - Download StoredProc.sql
3. **Verify Script Accessibility**:
   - Ensure you can open each `.sql` file in a text editor or Oracle SQL Developer to confirm they are not corrupted.

#### 2.2 Execute the Scripts in Order

1. **Run** `SequenceCreation.sql`:
   - **Purpose**: Creates sequences for auto-incrementing IDs (e.g., `CUSTOMER_SEQ`, `VEHICLE_SEQ`).
   - Open `SequenceCreation.sql` in Oracle SQL Developer:
     - Drag the file into the Oracle SQL Developer window, or use `File > Open` to load it.
   - Execute the script:
     - Click the `Run Script` button (F5), or highlight the entire script and press `Ctrl+Enter`.
   - Check for errors:
     - Review the `Script Output` pane at the bottom for any error messages.
     - If errors occur, ensure you’re connected to the correct schema and have the necessary permissions.
2. **Run** `TableCreation.sql`:
   - **Purpose**: Creates tables (`CUSTOMERS`, `VEHICLE`, `MECHANIC`, `SERVICERECORD`, `USERS`, etc.) with constraints, indexes, and sample data for testing.
   - Open `TableCreation.sql` in Oracle SQL Developer.
   - Execute the script using `Run Script` (F5).
   - Verify successful execution by checking the `Script Output` pane for errors.
3. **Run** `TriggerCreation.sql`:
   - **Purpose**: Creates triggers to auto-increment IDs using sequences (e.g., `CUSTOMERS_BI` trigger).
   - Open `TriggerCreation.sql` in Oracle SQL Developer.
   - Execute the script with `Run Script` (F5).
   - Confirm no errors in the output.
4. **Run** `IndexCreation.sql`:
   - **Purpose**: Creates indexes for uniqueness and performance (e.g., on `CUSTOMERS.EMAIL`, `VEHICLE.LICENSEPLATE`).
   - Open `IndexCreation.sql` in Oracle SQL Developer.
   - Execute the script using `Run Script` (F5).
   - Check for errors in the `Script Output` pane.
5. **Run** `PackageCreation.sql`:
   - **Purpose**: Defines PL/SQL packages like `CUSTOMER_PKG` (e.g., `Get_All_Customers`) and `SERVICERECORD_PKG` (e.g., `Get_Assigned_Tasks`).
   - Open `PackageCreation.sql` in Oracle SQL Developer.
   - Execute the script with `Run Script` (F5).
   - Verify no errors occur.
6. **Run** `ProcedureCreation.sql`:
   - **Purpose**: Creates stored procedures for CRUD operations (e.g., `MANAGECUSTOMERS`, `MANAGEVEHICLES`).
   - Open `ProcedureCreation.sql` in Oracle SQL Developer.
   - Execute the script using `Run Script` (F5).
   - Check for errors in the output.
7. **Run** `StoredProc.sql`:
   - **Purpose**: Implements additional procedures for dashboard features (e.g., `GetMostRequestedService`, `UpdateServiceStatus`).
   - Open `StoredProc.sql` in Oracle SQL Developer.
   - Execute the script with `Run Script` (F5).
   - Confirm successful execution by checking the `Script Output` pane.

### Step 3: Verify the Database

This step ensures that the database has been set up correctly, all objects are created, and the sample data required for testing is present.

#### 3.1 Check Database Objects

1. **Verify Tables**:
   - In Oracle SQL Developer, expand the `Tables` node under your connection in the `Connections` pane.
   - Confirm the following tables are present:
     - `CUSTOMERS`
     - `VEHICLE`
     - `MECHANIC`
     - `SERVICERECORD`
     - `USERS`
     - Additional tables like `ROLE`, `USERROLE`, etc., may also be present depending on the schema design.
   - If any tables are missing, re-run `TableCreation.sql` and check for errors.
2. **Verify Sequences**:
   - Expand the `Sequences` node.
   - Confirm sequences like `CUSTOMER_SEQ`, `VEHICLE_SEQ`, `SERVICE_SEQ`, etc., are created.
   - If missing, re-run `SequenceCreation.sql`.
3. **Verify Triggers**:
   - Expand the `Triggers` node.
   - Confirm triggers like `CUSTOMERS_BI`, `VEHICLE_BI`, etc., are present.
   - These triggers should auto-increment IDs using sequences.
   - If missing, re-run `TriggerCreation.sql`.
4. **Verify Indexes**:
   - Expand the `Indexes` node.
   - Confirm indexes on columns like `CUSTOMERS.EMAIL`, `VEHICLE.LICENSEPLATE`, etc., are created.
   - If missing, re-run `IndexCreation.sql`.
5. **Verify Packages and Procedures**:
   - Expand the `Packages` node.
   - Confirm packages like `CUSTOMER_PKG` and `SERVICERECORD_PKG` are present.
   - Expand the `Procedures` node.
   - Confirm procedures like `MANAGECUSTOMERS`, `GetAssignedTasks`, `GetMostRequestedService`, etc., are present.
   - If missing, re-run `PackageCreation.sql`, `ProcedureCreation.sql`, or `StoredProc.sql` as needed.

#### 3.2 Verify Sample Data

1. **Check Sample Customers**:

   - Confirm that sample customers are present (as inserted by `TableCreation.sql`).

   - Open a new SQL worksheet in Oracle SQL Developer:

     - Right-click your connection and select `Open SQL Worksheet`.

   - Run the following query:

     ```
     SELECT * FROM CUSTOMERS;
     ```

   - Verify that sample customers are listed in the `Query Result` pane.

   - You should see columns like `CUSTOMERID`, `NAME`, `EMAIL`, `PHONE` with sample data (e.g., `John Doe`, `john.doe@example.com`).

   - If no data is present, re-run `TableCreation.sql` and check for errors.

2. **Verify Vehicle Data**:

   - Query the `VEHICLE` table to ensure vehicles are present:

     - In the SQL worksheet, run:

       ```
       SELECT * FROM VEHICLE;
       ```

     - Verify that vehicles are listed in the `Query Result` pane.

     - Check columns like `VEHICLEID`, `MAKE`, `MODEL`, `YEAR`, `LICENSEPLATE`, `OWNERID`.

   - Confirm vehicles are linked to customers via the `OWNERID` column:

     - Run the following query to join `VEHICLE` with `CUSTOMERS`:

       ```
       SELECT v.VEHICLEID, v.MAKE, v.MODEL, v.LICENSEPLATE, c.NAME 
       FROM VEHICLE v 
       JOIN CUSTOMERS c ON v.OWNERID = c.CUSTOMERID;
       ```

     - Ensure each vehicle has a corresponding customer name.

     - If no vehicles are present or `OWNERID` is not linked correctly, re-run `TableCreation.sql`.

#### 3.3 Ensure Test Users Are Present

1. **Query the** `USERS` **Table**:

   - In the SQL worksheet, run the following query to check for test users:

     ```
     SELECT * FROM USERS;
     ```

   - View the results in the `Query Result` pane.

   - Check columns like `USERID`, `USERNAME`, `PASSWORD`, `EMAIL`, `ROLEID` (if applicable).

2. **Verify Usernames**:

   - Ensure the following users are present in the query results:
     - `john_admin` (Admin user)
     - `jane` (Mechanic user)
     - `alice` (Mechanic user)
     - `bob_mech` (Mechanic user)
   - If any users are missing, re-run `TableCreation.sql` to populate the `USERS` table with sample data.

3. **Check User Roles**:

   - Query the `ROLE` and `USERROLE` tables (if applicable) to confirm roles:

     - Run the following query:

       ```
       SELECT u.USERNAME, r.ROLE_NAME 
       FROM USERS u 
       JOIN USERROLE ur ON u.USERID = ur.USERID 
       JOIN ROLE r ON ur.ROLEID = r.ROLEID;
       ```

     - If your schema doesn’t use `USERROLE` and `ROLE` tables, check the `USERS` table for a role column (e.g., `ROLE` or `ROLEID`).

   - Verify the roles in the query results:

     - `john_admin` should have the `Admin` role.
     - `jane`, `alice`, and `bob_mech` should have the `Employee` role.

   - If roles are incorrect or missing, re-run `TableCreation.sql` to ensure the sample data includes correct role assignments.

### Step 4: Update Hibernate Configuration

This step configures the application to connect to the database using Hibernate, ensuring the Java application can interact with the Oracle database.

#### 4.1 Locate the Hibernate Configuration File

1. **Navigate to the File**:
   - In your local project directory, go to the `src/main/resources/` folder.
   - Look for the `hibernate.cfg.xml` file.
   - If the file is missing, ensure you have the correct project structure or create a new `hibernate.cfg.xml` with the necessary configuration (consult your project lead or documentation for a template).
2. **Open the File**:
   - Open `hibernate.cfg.xml` in a text editor (e.g., Notepad, VS Code) or within Eclipse:
     - In Eclipse, navigate to `src/main/resources` in the Project Explorer.
     - Right-click `hibernate.cfg.xml` and select `Open With > Text Editor`.

#### 4.2 Update Database Connection Details

1. **Edit the Connection Properties**:

   - In `hibernate.cfg.xml`, locate the following properties:

     ```
     <property name="hibernate.connection.url">jdbc:oracle:thin:@<host>:<port>:<sid></property>
     <property name="hibernate.connection.username">your-username</property>
     <property name="hibernate.connection.password">your-password</property>
     ```

   - These properties define the database connection URL, username, and password.

2. **Replace Placeholder Values**:

   - Replace the placeholders with your actual database details:

     - `<host>`: The database server hostname (e.g., `localhost` or `dbserver.example.com`).
     - `<port>`: The database port (e.g., `1521`).
     - `<sid>`: The database SID (e.g., `orcl`).
     - `your-username`: Your database username.
     - `your-password`: Your database password.

   - Example after replacement:

     ```
     <property name="hibernate.connection.url">jdbc:oracle:thin:@localhost:1521:orcl</property>
     <property name="hibernate.connection.username">myuser</property>
     <property name="hibernate.connection.password">mypassword</property>
     ```

   - Ensure the values match the credentials used in Step 1 to connect to the database.

3. **Save the File**:

   - Save the changes to `hibernate.cfg.xml`:
     - In a text editor, use `File > Save`.
     - In Eclipse, press `Ctrl+S` or use `File > Save`.

#### 4.3 Verify Hibernate Mappings

1. **Check Entity Classes**:

   - Navigate to `src/main/java/com/vehiclemaintenance/model/` (or wherever your Hibernate entity classes are stored).
   - Open the entity classes, such as:
     - `Customer.java`
     - `Vehicle.java`
     - `ServiceRecord.java`
     - `User.java`
   - If the `model` package doesn’t exist, check with your project lead or documentation for the location of Hibernate entity classes.

2. **Compare with Database Schema**:

   - Ensure the fields in each entity class match the column names in the corresponding database tables.

   - Example for `Customer.java`:

     - Query the `CUSTOMERS` table to check its structure:

       ```
       DESC CUSTOMERS;
       ```

     - The `CUSTOMERS` table should have columns: `CUSTOMERID`, `NAME`, `EMAIL`, `PHONE`.

     - Open `Customer.java` and verify it has fields like:

       ```
       private Long customerId;
       private String name;
       private String email;
       private String phone;
       ```

     - Check for Hibernate annotations (e.g., `@Column`) to ensure fields map to the correct column names:

       ```
       @Id
       @Column(name="CUSTOMERID")
       private Long customerId;
       
       @Column(name="NAME")
       private String name;
       
       @Column(name="EMAIL")
       private String email;
       
       @Column(name="PHONE")
       private String phone;
       ```

3. **Check Other Entities**:

   - Repeat the comparison for other entities:

     - `Vehicle.java`:

       - Table: `VEHICLE`

       - Columns: `VEHICLEID`, `MAKE`, `MODEL`, `YEAR`, `LICENSEPLATE`, `OWNERID`

       - Expected fields:

         ```
         private Long vehicleId;
         private String make;
         private String model;
         private int year;
         private String licensePlate;
         private Long ownerId;
         ```

     - `ServiceRecord.java`:

       - Table: `SERVICERECORD`

       - Columns: `SERVICEID`, `VEHICLEID`, `SERVICEDATE`, `DESCRIPTION`, `MECHANICID`, `STATUS`

       - Expected fields:

         ```
         private Long serviceId;
         private Long vehicleId;
         private Date serviceDate;
         private String description;
         private Long mechanicId;
         private String status;
         ```

     - `User.java`:

       - Table: `USERS`

       - Columns: `USERID`, `USERNAME`, `PASSWORD`, `EMAIL`, `ROLEID`

       - Expected fields:

         ```
         private Long userId;
         private String username;
         private String password;
         private String email;
         private Long roleId;
         ```

4. **Fix Any Mismatches**:

   - If there are discrepancies (e.g., a field name doesn’t match a column name), update the entity class:

     - Adjust the field name to match the column name, or

     - Use Hibernate annotations to map correctly:

       ```
       @Column(name="LICENSEPLATE")
       private String licensePlate;
       ```

   - Save the updated entity classes.

5. **Test the Connection (Optional)**:

   - After updating `hibernate.cfg.xml` and verifying mappings, you can test the connection by running the application (see Setup Instructions).
   - If Hibernate throws errors (e.g., table not found, column mismatch), revisit this step to correct the mappings.

## Notes on Column Mismatches

- There may be minor mismatches between the column names in the database and the UI labels in the app (e.g., `LICENSEPLATE` in the database vs. "Plate" in the UI, or `NAME` in `CUSTOMERS` being split into `FirstName` and `LastName` in the UI).
- These mismatches are handled in the JavaFX controllers or Hibernate mappings:
  - For example, the `SERVICERECORD_PKG.Get_Assigned_Tasks` procedure returns `c.FirstName || ' ' || c.LastName` as the customer name, but the `CUSTOMERS` table stores it as a single `NAME` column. The frontend splits this as needed.
  - Similarly, `Mechanic` names in the UI (e.g., in `currentJobsTable`) can be fetched by joining with the `MECHANIC` table using `MechanicID`.

If you encounter issues, refer to the Troubleshooting page for help with database connection or data population problems.