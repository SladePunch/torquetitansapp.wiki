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
```

### 2. Configure Eclipse

1. **Import the Project**:

   - Open Eclipse.
   - Go to `File > Import > General > Existing Projects into Workspace`.
   - Select the cloned repository folder and import the project.

2. **Set Up JavaFX**:

   - Ensure JavaFX SDK is installed.

   - In Eclipse, right-click the project and go to `Properties > Java Build Path > Modulepath`.

   - Add the JavaFX SDK by selecting `Add External JARs` and pointing to the `lib` folder of your JavaFX SDK.

   - Update the `Run Configuration`:

     - Go to `Run > Run Configurations > Java Application > Main`.

     - In the `VM Arguments`, add:

       ```
       --module-path "<path-to-javafx-sdk>/lib" --add-modules javafx.controls,javafx.fxml
       ```

3. **Add Dependencies**:

   - The project includes a `lib` folder with required dependencies (e.g., Hibernate, Oracle JDBC).
   - In Eclipse, go to `Properties > Java Build Path > Classpath`.
   - Add all JARs from the `lib` folder using `Add External JARs`.

### 3. Set Up the Database

1. **VPN Access**:

   - Log in to the VPN using your credentials to access the Oracle database server.

2. **Run Backend Scripts**:

   - Open Oracle SQL Developer.
   - Connect to the database using your credentials.
   - Run the provided SQL scripts to create the necessary tables, procedures, and packages. (Note: Scripts will be provided separately by the project owner.)
   - Ensure the following tables are created:
     - `Users` (for authentication and role-based access)
     - `Customer`
     - `Vehicle`
     - `Mechanic`
     - `ServiceRecord`

3. **Verify Database Connection**:

   - Update the Hibernate configuration file (`hibernate.cfg.xml`) in `src/main/resources` with your database credentials:

     ```xml
     <property name="hibernate.connection.url">jdbc:oracle:thin:@<host>:<port>:<sid></property>
     <property name="hibernate.connection.username">your-username</property>
     <property name="hibernate.connection.password">your-password</property>
     ```

### 4. Run the Application

1. **Build the Project**:
   - In Eclipse, clean and build the project: `Project > Clean`.
2. **Run the Main Class**:
   - Open `src/main/java/com/vehiclemaintenance/Main.java`.
   - Right-click and select `Run As > Java Application`.
3. **Login**:
   - The application will open with a login screen.
   - Use the following test credentials:
     - **Admin**:
       - Username: `john_admin`
       - Password: (Provided separately or set in the database)
     - **Mechanics**:
       - Username: `jane`, `alice`, or `bob_mech`
       - Password: (Provided separately or set in the database)

---

## File Structure

### Key Files

- `src/main/java/com/vehiclemaintenance/controller/AdminDashboardController.java`:
  - Controller for the admin dashboard.
  - Handles customer and vehicle management, mechanic assignment, and service record viewing.
- `src/main/java/com/vehiclemaintenance/controller/MechanicDashboardController.java`:
  - Controller for the mechanic dashboard.
  - Manages task status updates (mark as ongoing/complete).
- `src/main/resources/admin_dashboard.fxml`:
  - FXML layout for the admin dashboard.
  - Includes tabs for "Services and Jobs" and "Customers and Vehicles".
- `src/main/resources/mechanic_dashboard.fxml`:
  - FXML layout for the mechanic dashboard.
  - Displays pending/ongoing and completed tasks.
- `src/main/resources/styles.css`:
  - CSS stylesheet for the entire application.
  - Defines styles for buttons, tables, labels, and more.
- `src/main/resources/hibernate.cfg.xml`:
  - Hibernate configuration file for database connectivity.
- `lib/`:
  - Folder containing dependencies (e.g., Hibernate, Oracle JDBC).

### File Details

#### `admin_dashboard.fxml`

This file defines the layout for the admin dashboard using JavaFX FXML. It includes:

- A `TabPane` with two tabs:
  - **Services and Jobs**: Displays current jobs and recently completed services.
  - **Customers and Vehicles**: Manages customers and their vehicles.
- A `SplitPane` for each tab to organize content.
- Tables for displaying data (e.g., `currentJobsTable`, `servicesTable`, `customersTable`, `vehiclesTable`).
- Buttons for actions (e.g., `Add Customer`, `Assign Mechanic`, `Refresh`).
- A `TextArea` for displaying vehicle details.
- A `ComboBox` for selecting mechanics.

**Content**:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?import javafx.scene.control.*?>
<?import javafx.scene.layout.*?>

<VBox xmlns="http://javafx.com/javafx/17" xmlns:fx="http://javafx.com/fxml/1"
      fx:controller="com.vehiclemaintenance.controller.AdminDashboardController" 
      spacing="10" prefWidth="800" stylesheets="@styles.css" styleClass="root">
    <HBox spacing="10" alignment="CENTER">
        <Button fx:id="refresh" text="Refresh" onAction="#refreshServicesAndJobs" styleClass="button refresh"/>
        <Button fx:id="logout" text="Logout" onAction="#logout" styleClass="button logout"/>
    </HBox>
    <TabPane fx:id="adminPane" prefWidth="780">
        <Tab text="Services and Jobs" closable="false">
            <SplitPane orientation="VERTICAL" dividerPositions="0.5">
                <VBox spacing="10" alignment="CENTER">
                    <Label fx:id="title" text="Current Jobs" styleClass="label table-title"/>
                    <TableView fx:id="currentJobsTable" prefWidth="780">
                        <columns>
                            <TableColumn fx:id="jobCustomerColumn" text="Customer" prefWidth="200"/>
                            <TableColumn fx:id="jobPlateColumn" text="Vehicle (Plate)" prefWidth="150"/>
                            <TableColumn fx:id="jobServiceTypeColumn" text="Service Type" prefWidth="150"/>
                            <TableColumn fx:id="jobStatusColumn" text="Status" prefWidth="150"/>
                            <TableColumn fx:id="jobMechanicColumn" text="Mechanic" prefWidth="150"/>
                        </columns>
                    </TableView>
                </VBox>
                <VBox spacing="10" alignment="CENTER">
                    <Label fx:id="title" text="Recently Completed Services" styleClass="label table-title"/>
                    <TableView fx:id="servicesTable" prefWidth="780">
                        <columns>
                            <TableColumn fx:id="serviceIdColumn" text="Service ID" prefWidth="100"/>
                            <TableColumn fx:id="vehiclePlateColumn" text="Vehicle (Plate)" prefWidth="150"/>
                            <TableColumn fx:id="serviceTypeColumn" text="Service Type" prefWidth="200"/>
                            <TableColumn fx:id="mechanicColumn" text="Mechanic" prefWidth="150"/>
                            <TableColumn fx:id="dateColumn" text="Date" prefWidth="150"/>
                        </columns>
                    </TableView>
                    <HBox spacing="10" alignment="CENTER">
                        <Label fx:id="totalServicesLabel" text="Total Services Completed: 0" styleClass="label-small"/>
                        <Label fx:id="mostRequestedLabel" text="Most Requested Service: N/A" styleClass="label-small"/>
                    </HBox>
                </VBox>
            </SplitPane>
        </Tab>
        <Tab text="Customers and Vehicles" closable="false">
            <SplitPane orientation="HORIZONTAL" dividerPositions="0.5">
                <VBox spacing="10" minWidth="200" alignment="CENTER">
                    <HBox spacing="10">
                        <TextField fx:id="searchField" layoutX="10" layoutY="650" prefWidth="300" promptText="Enter name, email, or phone"/>
                        <Button text="Clear Search" onAction="#clearSearch" styleClass="button"/>
                    </HBox>
                    <Label fx:id="title" text="Customers"/>
                    <TableView fx:id="customersTable" layoutX="10" layoutY="10" prefHeight="400" prefWidth="600">
                        <columns>
                            <TableColumn fx:id="nameColumn" text="Name" prefWidth="120"/>
                            <TableColumn fx:id="emailColumn" text="Email" prefWidth="200"/>
                            <TableColumn fx:id="phoneColumn" text="Phone" prefWidth="120"/>
                            <TableColumn fx:id="vehiclesCountColumn" text="Vehicles" prefWidth="60"/>
                        </columns>
                    </TableView>
                    <HBox spacing="10" alignment="CENTER">
                        <Button fx:id="add" text="Add Customer" onAction="#addCustomer" styleClass="button add-customer"/>
                        <Button fx:id="edit" text="Edit Customer" onAction="#editCustomer" styleClass="button"/>
                        <Button fx:id="delete" text="Delete Customer" onAction="#deleteCustomer" styleClass="button"/>
                    </HBox>
                </VBox>
                <VBox spacing="10" minWidth="200" alignment="CENTER">
                    <Label fx:id="title" text="Vehicles"/>
                    <TableView fx:id="vehiclesTable" layoutX="10" layoutY="420" prefHeight="200" prefWidth="600">
                        <columns>
                            <TableColumn fx:id="vehicleIdColumn" text="Vehicle ID" prefWidth="80"/>
                            <TableColumn fx:id="makeColumn" text="Make" prefWidth="120"/>
                            <TableColumn fx:id="modelColumn" text="Model" prefWidth="120"/>
                            <TableColumn fx:id="yearColumn" text="Year" prefWidth="70"/>
                            <TableColumn fx:id="plateColumn" text="Plate" prefWidth="100"/>
                        </columns>
                    </TableView>
                    <HBox spacing="10" alignment="CENTER">
                        <Button fx:id="add" text="Add Vehicle" onAction="#addVehicle" styleClass="button add-vehicle"/>
                        <Button fx:id="edit" text="Edit Vehicle" onAction="#editVehicle" styleClass="button"/>
                        <Button fx:id="delete" text="Delete Vehicle" onAction="#deleteVehicle" styleClass="button"/>
                    </HBox>
                    <Label fx:id="title" text="Vehicle Details"/>
                    <TextArea fx:id="vehicleDetailsArea" editable="false" prefWidth="380" prefHeight="150"/>
                    <HBox spacing="10">
                        <Label text="Assign Mechanic:"/>
                        <ComboBox fx:id="mechanicComboBox" prefWidth="200"/>
                        <Button fx:id="assign" text="Assign" onAction="#assignMechanic" styleClass="button"/>
                    </HBox>
                </VBox>
            </SplitPane>
        </Tab>
    </TabPane>
</VBox>
```

#### `mechanic_dashboard.fxml`

This file defines the layout for the mechanic dashboard using JavaFX FXML. It includes:

- A welcome label at the top.
- Tables for displaying pending/ongoing tasks and completed tasks.
- Buttons to mark tasks as ongoing or complete.
- A logout button.

**Content**:

```xml
<?xml version="1.0" encoding="UTF-8"?>

<?import javafx.scene.control.*?>
<?import javafx.scene.layout.*?>

<BorderPane xmlns="http://javafx.com/javafx/17" xmlns:fx="http://javafx.com/fxml/1" 
            fx:controller="com.vehiclemaintenance.controller.MechanicDashboardController"
            stylesheets="@/styles.css">
    <top>
        <HBox alignment="CENTER" spacing="10">
            <Label fx:id="welcomeLabel" text="Welcome, Mechanic" styleClass="label welcome-title"/>
            <Region HBox.hgrow="ALWAYS"/>
            <Button fx:id="logoutButton" text="Logout" onAction="#logout" styleClass="button logout"/>
        </HBox>
    </top>
    <center>
        <VBox fx:id="mechanicPane" spacing="10" alignment="CENTER">
            <Label fx:id="title" text="Pending/Ongoing Tasks"/>
            <TableView fx:id="tasksTable" prefHeight="200.0" prefWidth="1000.0">
                <columns>
                    <TableColumn fx:id="descriptionColumn" prefWidth="200.0" text="Description"/>
                    <TableColumn fx:id="vehicleColumn" prefWidth="150.0" text="Vehicle"/>
                    <TableColumn fx:id="customerColumn" prefWidth="150.0" text="Customer"/>
                    <TableColumn fx:id="serviceDateColumn" prefWidth="100.0" text="Service Date"/>
                    <TableColumn fx:id="statusColumn" prefWidth="100.0" text="Status"/>
                </columns>
            </TableView>
            <HBox spacing="10">
                <Button fx:id="markOngoingButton" text="Mark as Ongoing" onAction="#markAsOngoing" styleClass="button mark-ongoing"/>
                <Button fx:id="markCompleteButton" text="Mark as Complete" onAction="#markAsComplete" styleClass="button mark-complete"/>
            </HBox>
            <Label fx:id="title" text="Completed Tasks"/>
            <TableView fx:id="completedTasksTable" prefHeight="200.0" prefWidth="1000.0">
                <columns>
                    <TableColumn fx:id="completedDescriptionColumn" prefWidth="200.0" text="Description"/>
                    <TableColumn fx:id="completedVehicleColumn" prefWidth="150.0" text="Vehicle"/>
                    <TableColumn fx:id="completedCustomerColumn" prefWidth="150.0" text="Customer"/>
                    <TableColumn fx:id="completedServiceDateColumn" prefWidth="100.0" text="Service Date"/>
                    <TableColumn fx:id="completedStatusColumn" prefWidth="100.0" text="Status"/>
                </columns>
            </TableView>
        </VBox>
    </center>
</BorderPane>
```

#### `styles.css`

This file defines the styling for the entire application using CSS. It includes:

- A blue gradient background theme.
- Styles for labels, buttons, tables, text fields, and other UI elements.
- Color-coded buttons for different actions (e.g., green for login, red for logout, teal for refresh/mark as complete).
- Hover and press effects for interactive elements.
- Specific styles for the login, admin, and mechanic dashboards.

**Content**:

```css
/* Root Styles (Apply to All Dashboards) */
.root {
    -fx-font-family: "Segoe UI", "Arial", sans-serif;
    -fx-background-color: linear-gradient(to bottom right, #1e3c72, #2a5298);
    -fx-padding: 20px;
}

/* Labels */
.label {
    -fx-font-size: 16px;
    -fx-text-fill: #ffffff;
    -fx-font-weight: bold;
}

/* Title Labels (e.g., "Login", "Welcome, Mechanic", "Pending/Ongoing Tasks") */
.label.title-label {
    -fx-font-size: 28px;
    -fx-text-fill: #ffffff;
    -fx-font-weight: bold;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.3), 10, 0.5, 0, 2);
    -fx-padding: 10px;
}

#title, .label.table-title {
    -fx-font-size: 20px;
    -fx-text-fill: #FEECE0; /* Light blue to match theme */
    -fx-font-weight: bold;
    -fx-alignment: center;
    -fx-border-color: #FFFFFF; /* Subtle underline effect */
    -fx-border-width: 0 0 2px 0; /* Only bottom border */
    -fx-padding: 5px 0;
}

/* Small Labels (e.g., "Total Services Completed", "Most Requested Service") */
.label-small {
    -fx-font-size: 14px;
    -fx-text-fill: #ffffff;
    -fx-font-weight: normal;
    -fx-border-color: #2a5298; /* Darker blue border */
    -fx-border-width: 1px;
    -fx-border-radius: 5px;
    -fx-background-color: rgba(255, 255, 255, 0.1); /* Slight background for contrast */
    -fx-background-radius: 5px;
    -fx-padding: 5px 10px;
}

/* Welcome Title (Mechanic Dashboard - "Welcome, Mechanic") */
#welcomeLabel, .label.welcome-title {
    -fx-font-size: 32px;
    -fx-text-fill: #2DD4BF; /* Teal to match "Mark as Complete" */
    -fx-font-weight: bold;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.3), 10, 0.5, 0, 2);
    -fx-padding: 10px;
}

/* Error Label (Login Dashboard) */
.label.error-label {
    -fx-font-size: 14px;
    -fx-text-fill: #f54242;
    -fx-font-weight: bold;
}

/* Text Fields (e.g., Username, Password, Search Field) */
.text-field {
    -fx-background-color: #ffffff;
    -fx-background-radius: 10px;
    -fx-border-radius: 10px;
    -fx-border-color: #1e3c72;
    -fx-border-width: 2px;
    -fx-font-size: 14px;
    -fx-padding: 10px;
    -fx-text-fill: #1e3c72;
    -fx-prompt-text-fill: #a0a0a0;
}

.text-field:focused {
    -fx-border-color: #2a5298;
    -fx-border-width: 3px;
    -fx-effect: dropshadow(gaussian, rgba(42, 82, 152, 0.5), 5, 0.5, 0, 0);
}

/* Text Area (Admin Dashboard - Vehicle Details) */
.text-area {
    -fx-background-color: #ffffff;
    -fx-background-radius: 10px;
    -fx-border-radius: 10px;
    -fx-border-color: #1e3c72;
    -fx-border-width: 2px;
    -fx-font-size: 14px;
    -fx-text-fill: #1e3c72;
}

.text-area .content {
    -fx-background-color: #ffffff;
}

/* Buttons (e.g., Login, Refresh, Logout, Add Customer, Mark as Complete) */
.button {
    -fx-background-radius: 15px;
    -fx-border-radius: 15px;
    -fx-text-fill: #ffffff;
    -fx-font-size: 14px;
    -fx-font-weight: bold;
    -fx-padding: 10px 20px;
    -fx-cursor: hand;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.3), 5, 0.5, 0, 1);
}

/* Default Button Style (for buttons not specifically styled) */
.button:default {
    -fx-background-color: linear-gradient(to bottom, #2a5298, #1e3c72);
}

.button:default:hover {
    -fx-background-color: linear-gradient(to bottom, #3b6db0, #2a5298);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

.button:default:pressed {
    -fx-background-color: linear-gradient(to bottom, #1e3c72, #2a5298);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

/* Specific Button Styles with Color Coding */
#loginButton, .button:login {
    -fx-background-color: linear-gradient(to bottom, #34D399, #10B981); /* Green for Login */
}

#loginButton:hover, .button:login:hover {
    -fx-background-color: linear-gradient(to bottom, #6EE7B7, #34D399);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

#loginButton:pressed, .button:login:pressed {
    -fx-background-color: linear-gradient(to bottom, #10B981, #34D399);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

#logoutButton, #logout, .button:logout {
    -fx-background-color: linear-gradient(to bottom, #FF6B6B, #EF4444); /* Red for Logout */
}

#logoutButton:hover, #logout:hover, .button:logout:hover {
    -fx-background-color: linear-gradient(to bottom, #FCA5A5, #FF6B6B);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

#logoutButton:pressed, #logout:pressed, .button:logout:pressed {
    -fx-background-color: linear-gradient(to bottom, #EF4444, #FF6B6B);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

#add, .button:add-customer {
    -fx-background-color: linear-gradient(to bottom, #60A5FA, #3B82F6); /* Blue for Add Customer */
}

#add, .button:add-customer:hover {
    -fx-background-color: linear-gradient(to bottom, #93C5FD, #60A5FA);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

#add, .button:add-customer:pressed {
    -fx-background-color: linear-gradient(to bottom, #3B82F6, #60A5FA);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

#add, .button:add-vehicle:hover {
    -fx-background-color: linear-gradient(to bottom, #93C5FD, #60A5FA);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

#add, .button:add-vehicle:pressed {
    -fx-background-color: linear-gradient(to bottom, #3B82F6, #60A5FA);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

#refresh, .button.refresh {
    -fx-background-color: linear-gradient(to bottom, #2DD4BF, #14B8A6); /* Teal for Refresh */
}

#refresh, .button.refresh:hover {
    -fx-background-color: linear-gradient(to bottom, #5EEAD4, #2DD4BF);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

#refresh, .button.refresh:pressed {
    -fx-background-color: linear-gradient(to bottom, #14B8A6, #2DD4BF);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

#edit, .button.edit {
    -fx-background-color: linear-gradient(to bottom, #d2eb34, #4B5563); /* Gray-blue for Edit */
}

.button.edit:hover {
    -fx-background-color: linear-gradient(to bottom, #9CA3AF, #6B7280);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

.button.edit:pressed {
    -fx-background-color: linear-gradient(to bottom, #4B5563, #d2eb34);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

#delete, .button.delete {
    -fx-background-color: linear-gradient(to bottom, #F87171, #EF4444); /* Muted red for Delete */
}

.button.delete:hover {
    -fx-background-color: linear-gradient(to bottom, #FCA5A5, #F87171);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

.button.delete:pressed {
    -fx-background-color: linear-gradient(to bottom, #EF4444, #F87171);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

#assign, .button.assign {
    -fx-background-color: linear-gradient(to bottom, #A78BFA, #8B5CF6); /* Purple for Assign */
}

.button.assign:hover {
    -fx-background-color: linear-gradient(to bottom, #C4B5FD, #A78BFA);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

.button.assign:pressed {
    -fx-background-color: linear-gradient(to bottom, #8B5CF6, #A78BFA);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

#markOngoingButton, .button:mark-ongoing {
    -fx-background-color: linear-gradient(to bottom, #A78BFA, #8B5CF6); /* Purple for Mark as Ongoing */
}

#markOngoingButton:hover, .button:mark-ongoing:hover {
    -fx-background-color: linear-gradient(to bottom, #C4B5FD, #A78BFA);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

#markOngoingButton:pressed, .button:mark-ongoing:pressed {
    -fx-background-color: linear-gradient(to bottom, #8B5CF6, #A78BFA);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

#markCompleteButton, .button:mark-complete {
    -fx-background-color: linear-gradient(to bottom, #2DD4BF, #14B8A6); /* Teal for Mark as Complete */
}

#markCompleteButton:hover, .button:mark-complete:hover {
    -fx-background-color: linear-gradient(to bottom, #5EEAD4, #2DD4BF);
    -fx-scale-x: 1.05;
    -fx-scale-y: 1.05;
    -fx-effect: dropshadow(gaussian, rgba(0, 0, 0, 0.5), 10, 0.5, 0, 2);
}

#markCompleteButton:pressed, .button:mark-complete:pressed {
    -fx-background-color: linear-gradient(to bottom, #14B8A6, #2DD4BF);
    -fx-scale-x: 0.95;
    -fx-scale-y: 0.95;
}

/* Tables (e.g., Current Jobs, Recent Services, Customers, Vehicles, Tasks, Completed Tasks) */
.table-view {
    -fx-background-color: #E0F2FE; /* Light Blue Background for All Tables */
    -fx-background-radius: 10px;
    -fx-border-radius: 10px;
    -fx-border-color: #1e3c72;
    -fx-border-width: 2px;
}

.table-view .column-header-background {
    -fx-background-color: #60A5FA !important; /* Light blue for headers */
    -fx-background-radius: 10px 10px 0 0;
}

.table-view .column-header .label {
    -fx-text-fill: #ffffff;
    -fx-font-weight: bold;
    -fx-font-size: 16px; /* Increased for better readability */
    -fx-padding: 5px;
}

.table-view .table-cell {
    -fx-text-fill: #1e3c72;
    -fx-font-size: 14px;
    -fx-alignment: center;
}

.table-row-cell {
    -fx-background-color: #E0F2FE; /* Light Blue for Rows */
}

.table-row-cell:odd {
    -fx-background-color: #BFDBFE; /* Slightly Darker Light Blue for Odd Rows */
}

.table-row-cell:hover {
    -fx-background-color: #BAE6FD; /* Slightly Darker on Hover */
}

.table-row-cell:selected {
    -fx-background-color: #93C5FD; /* Darker Light Blue for Selected Rows */
}

/* TabPane (Admin Dashboard) */
.tab-pane {
    -fx-background-color: rgba(255, 255, 255, 0.1);
    -fx-background-radius: 10px;
    -fx-border-radius: 10px;
    -fx-border-color: rgba(255, 255, 255, 0.3);
    -fx-border-width: 2px;
}

/* Ensure the tab content area is transparent */
.tab-pane .tab-content-area {
    -fx-background-color: transparent;
}

.tab-pane .tab-header-background {
    -fx-background-color: transparent;
}

.tab-pane .tab {
    -fx-background-color: #2a5298;
    -fx-background-radius: 10px 10px 0 0;
    -fx-border-radius: 10px 10px 0 0;
    -fx-border-color: rgba(255, 255, 255, 0.3);
    -fx-border-width: 2px 2px 0 2px;
}

.tab-pane .tab:selected {
    -fx-background-color: #ffffff;
    -fx-border-color: #1e3c72;
}

.tab-pane .tab .tab-label {
    -fx-text-fill: #ffffff;
    -fx-font-weight: bold;
}

.tab-pane .tab:selected .tab-label {
    -fx-text-fill: #1e3c72;
}

/* SplitPane (Admin Dashboard) */
.split-pane {
    -fx-background-color: transparent;
    -fx-background-insets: 0;
    -fx-padding: 0;
}

.split-pane-divider {
    -fx-background-color: #1e3c72;
    -fx-background-insets: 0 2 0 2;
}

/* ComboBox (Admin Dashboard - Assign Mechanic) */
.combo-box {
    -fx-background-color: #ffffff;
    -fx-background-radius: 10px;
    -fx-border-radius: 10px;
    -fx-border-color: #1e3c72;
    -fx-border-width: 2px;
}

.combo-box .list-cell {
    -fx-text-fill: #1e3c72;
    -fx-font-size: 14px;
}

.combo-box .list-cell:hover {
    -fx-background-color: #d3e0ea;
}

.combo-box .list-view {
    -fx-background-color: #ffffff;
    -fx-border-color: #1e3c72;
    -fx-border-width: 2px;
}

/* Specific Styles for Login Dashboard */
#login-pane {
    -fx-background-color: rgba(255, 255, 255, 0.1);
    -fx-background-radius: 20px;
    -fx-border-radius: 20px;
    -fx-border-color: rgba(255, 255, 255, 0.3);
    -fx-border-width: 2px;
    -fx-padding: 30px;
    -fx-alignment: center;
}

/* Specific Styles for Admin Dashboard */
#admin-pane {
    -fx-background-color: rgba(255, 255, 255, 0.1);
    -fx-background-radius: 20px;
    -fx-border-radius: 20px;
    -fx-border-color: rgba(255, 255, 255, 0.3);
    -fx-border-width: 2px;
    -fx-padding: 20px;
}

/* Specific Styles for Mechanic Dashboard */
#mechanic-pane {
    -fx-background-color: rgba(255, 255, 255, 0.1);
    -fx-background-radius: 20px;
    -fx-border-radius: 20px;
    -fx-border-color: rgba(255, 255, 255, 0.3);
    -fx-border-width: 2px;
    -fx-padding: 20px;
}
```

---

## Validation Rules

### Adding a Customer (`AdminDashboardController.addCustomer`)

- **Name**: Must not be empty.
- **Email**: Must be in a valid email format (e.g., `example@domain.com`).
  - Regex: `^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$`
- **Phone Number**: Must contain at least 10 digits.
  - Non-digit characters (e.g., `-`, `(`, `)`, spaces) are stripped before validation.
  - Regex (after stripping): `\d{10,}`

### Editing a Customer (`AdminDashboardController.editCustomer`)

- Same validation rules as adding a customer apply to name, email, and phone number fields.

### Adding a Vehicle (`AdminDashboardController.addVehicle`)

- **Make**: Must not be empty.
- **Model**: Must not be empty.
- **Year**: Must be exactly 4 digits (e.g., `2023`).
  - Regex: `^\d{4}$`
- **License Plate**: Must not be empty.

### Editing a Vehicle (`AdminDashboardController.editVehicle`)

- Same validation rules as adding a vehicle apply to make, model, year, and license plate fields.

---

## Controller Methods

### `AdminDashboardController`

- `initialize()`: Sets up the dashboard, loads data into tables, and configures listeners for table selections and search functionality.
- `addCustomer()`: Opens a dialog to add a customer, validates name, email, and phone number, and adds the customer if valid.
- `editCustomer()`: Opens a dialog to edit a customer, validates name, email, and phone number, and updates the customer if valid.
- `deleteCustomer()`: Deletes a selected customer and their associated vehicles and service records.
- `addVehicle()`: Opens a dialog to add a vehicle for a selected customer, validates make, model, year, and license plate, and adds the vehicle if valid.
- `editVehicle()`: Opens a dialog to edit a vehicle, validates make, model, year, and license plate, and updates the vehicle if valid.
- `deleteVehicle()`: Deletes a selected vehicle.
- `assignMechanic()`: Assigns a mechanic to a vehicle for a service task, creating a new `ServiceRecord`.
- `refreshServicesAndJobs()`: Refreshes the services and jobs tables.
- `logout()`: Logs out the user and returns to the login screen.

### `MechanicDashboardController`

- `initialize()`: Loads pending/ongoing and completed tasks for the logged-in mechanic.
- `markAsOngoing()`: Marks a selected task as "Ongoing".
- `markAsComplete()`: Marks a selected task as "Completed".
- `logout()`: Logs out the mechanic and returns to the login screen.

---

## Testing Instructions

### Test Users

- **Admin**:
  - Username: `john_admin`
  - Password: (Provided separately or set in the database)
- **Mechanics**:
  - Username: `jane`, `alice`, or `bob_mech`
  - Password: (Provided separately or set in the database)

### Test Scenarios

#### Admin Dashboard

1. **Login as Admin**:
   - Log in using `john_admin`.
   - Verify that the admin dashboard loads with the "Services and Jobs" and "Customers and Vehicles" tabs.
2. **Services and Jobs Tab**:
   - Verify that the "Current Jobs" table shows pending/ongoing jobs.
   - Verify that the "Recently Completed Services" table shows completed services.
   - Check the labels for "Total Services Completed" and "Most Requested Service".
   - Click the "Refresh" button to reload the data.
3. **Customers and Vehicles Tab**:
   - **Add Customer**:
     - Click "Add Customer".
     - Try adding a customer with invalid inputs:
       - Email: `invalid-email` (should show "Invalid Email").
       - Phone: `123-456` (should show "Invalid Phone Number").
     - Add a customer with valid inputs (e.g., email: `john.doe@example.com`, phone: `(123) 456-7890`).
     - Verify the customer appears in the table.
   - **Edit Customer**:
     - Select a customer and click "Edit Customer".
     - Try editing with invalid inputs (same as above).
     - Edit with valid inputs and verify the changes.
   - **Delete Customer**:
     - Select a customer and click "Delete Customer".
     - Confirm the deletion and verify the customer is removed.
   - **Add Vehicle**:
     - Select a customer and click "Add Vehicle".
     - Try adding a vehicle with an invalid year (e.g., `123` or `202`).
     - Add a vehicle with a valid year (e.g., `2023`).
     - Verify the vehicle appears in the table.
   - **Edit Vehicle**:
     - Select a vehicle and click "Edit Vehicle".
     - Try editing with an invalid year (same as above).
     - Edit with a valid year and verify the changes.
   - **Delete Vehicle**:
     - Select a vehicle and click "Delete Vehicle".
     - Confirm the deletion and verify the vehicle is removed.
   - **Assign Mechanic**:
     - Select a vehicle, choose a mechanic from the `ComboBox`, and click "Assign".
     - Enter a service type (e.g., "Oil Change") and confirm.
     - Verify the new job appears in the "Current Jobs" table.
   - **Search Customers**:
     - Enter a customer’s name, email, or phone in the search field.
     - Verify the table filters to show matching customers.
     - Click "Clear Search" to reset the table.
4. **Logout**:
   - Click "Logout" and verify the application returns to the login screen.

#### Mechanic Dashboard

1. **Login as Mechanic**:
   - Log in using `jane`, `alice`, or `bob_mech`.
   - Verify that the mechanic dashboard loads with the welcome message (e.g., "Welcome, Jane").
2. **Pending/Ongoing Tasks**:
   - Verify the "Pending/Ongoing Tasks" table shows tasks assigned to the mechanic.
   - Select a task and click "Mark as Ongoing".
   - Verify the task’s status updates to "Ongoing".
   - Select the task again and click "Mark as Complete".
   - Verify the task moves to the "Completed Tasks" table.
3. **Completed Tasks**:
   - Verify the "Completed Tasks" table shows tasks marked as "Completed".
4. **Logout**:
   - Click "Logout" and verify the application returns to the login screen.

---

## Troubleshooting

- **Database Connection Issues**:
  - Ensure you are connected to the VPN.
  - Verify your database credentials in `hibernate.cfg.xml`.
  - Check that the backend scripts have been run in Oracle SQL Developer.
- **JavaFX Not Loading**:
  - Confirm that the JavaFX SDK is correctly added to the modulepath in Eclipse.
  - Check the VM arguments in the Run Configuration.
- **Tables Not Populating**:
  - Ensure there is data in the database.
  - Check the console for error messages during initialization.
- **Validation Errors**:
  - If validation fails unexpectedly, verify the input matches the regex patterns (e.g., email format, 10-digit phone number, 4-digit year).

---

## Future Enhancements

- Add pagination for large tables.
- Implement advanced search filters (e.g., by date range for services).
- Add input validation for additional fields (e.g., license plate format).
- Enhance the UI with more interactive elements (e.g., tooltips, animations).

---

*Last updated: April 20, 2025*