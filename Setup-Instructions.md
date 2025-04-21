This page provides a detailed breakdown of the steps to set up the Vehicle Maintenance App on your local machine. Follow each section carefully to ensure a successful setup.

## Prerequisites

Before starting, ensure you have the following:

- **Java Development Kit (JDK)**: JDK 22 or later.
- **Eclipse IDE**: Configured with JavaFX support.
- **JavaFX SDK**: Added as a modulepath in Eclipse.
- **Oracle SQL Developer**: For running the backend database scripts.
- **VPN Access**: Required to connect to the Oracle database server.
- **Dependencies**: Libraries for Hibernate, Oracle JDBC, and other dependencies (located in the `lib` folder of the repository).
- **Git**: To clone the repository.

## Setup Steps Breakdown

### Step 1: Clone the Repository

This step downloads the project code to your local machine.

#### 1.1 Open a Terminal or Command Prompt

1. **Launch a Terminal**:
   - On Windows, open Command Prompt (`cmd`), PowerShell, or Git Bash.
   - On macOS/Linux, open the Terminal.
2. **Verify Git Installation**:
   - Run the following command to ensure Git is installed:
     ```
     git --version
     ```
   - You should see a version number (e.g., `git version 2.39.2`). If not, install Git from [git-scm.com](https://git-scm.com/).

#### 1.2 Clone the Repository

1. **Run the Clone Command**:
   - Use the following command, replacing `<repository-url>` with the URL of your GitHub repository (e.g., `https://github.com/SladePunch/torquetitansapp`):
     ```
     git clone <repository-url>
     ```
   - Example:
     ```
     git clone https://github.com/SladePunch/torquetitansapp.git
     ```
2. **Wait for Cloning to Complete**:
   - Git will download the repository to your local machine.
   - You’ll see output indicating the progress and completion of the cloning process.

#### 1.3 Navigate to the Project Directory

1. **Change to the Cloned Directory**:
   - Run the following command to navigate into the project folder:
     ```
     cd torquetitansapp
     ```
2. **Verify Directory Contents**:
   - List the directory contents to ensure the project files are present:
     - On Windows (Command Prompt):
       ```
       dir
       ```
     - On macOS/Linux:
       ```
       ls
       ```
   - You should see folders like `src/`, `lib/`, `Backend Code/`, and files like `README.md`.

### Step 2: Configure Eclipse

This step sets up your development environment in Eclipse to work with JavaFX and the project dependencies.

#### 2.1 Import the Project

1. **Open Eclipse**:
   - Launch Eclipse IDE on your computer.
   - Ensure JavaFX support is configured (e.g., via the e(fx)clipse plugin).
2. **Import the Project into Eclipse**:
   - Go to the menu: `File > Import`.
   - In the dialog, expand `General` and select `Existing Projects into Workspace`.
   - Click `Next`.
3. **Select the Project Folder**:
   - In the `Select root directory` field, click `Browse` and navigate to the cloned `torquetitansapp` folder.
   - Ensure the project (`torquetitansapp`) appears in the `Projects` list.
   - Click `Finish` to import the project.
4. **Verify Project Import**:
   - In the Project Explorer (usually on the left), confirm the `torquetitansapp` project is listed.
   - Expand the project to see folders like `src`, `lib`, and `Backend Code`.

#### 2.2 Set Up JavaFX

1. **Ensure JavaFX SDK is Installed**:
   - Download the JavaFX SDK (version compatible with JDK 22, e.g., JavaFX 17) from [gluonhq.com](https://gluonhq.com/products/javafx/) if not already installed.
   - Extract the SDK to a known location (e.g., `/path/to/javafx-sdk-17`).
   - Note the path to the `lib` folder (e.g., `/path/to/javafx-sdk-17/lib`).
2. **Add JavaFX to the Modulepath**:
   - In Eclipse, right-click the `torquetitansapp` project in the Project Explorer.
   - Select `Properties`.
   - In the properties window, go to `Java Build Path`.
   - Select the `Modulepath` tab.
   - Click `Add External JARs`.
   - Navigate to the `lib` folder of your JavaFX SDK (e.g., `/path/to/javafx-sdk-17/lib`).
   - Select all JAR files (e.g., `javafx.controls.jar`, `javafx.fxml.jar`, etc.) and click `Open`.
   - Click `Apply and Close` to save the changes.
3. **Update the Run Configuration**:
   - Go to the menu: `Run > Run Configurations`.
   - In the left pane, under `Java Application`, select `Main` (or create a new configuration if it doesn’t exist):
     - If creating a new one, click the `New Configuration` button, name it `Main`, and set the main class to `com.vehiclemaintenance.Main`.
   - Select the `Arguments` tab.
   - In the `VM Arguments` field, add the following, replacing `<path-to-javafx-sdk>` with the actual path to your JavaFX SDK:
     ```
     --module-path "<path-to-javafx-sdk>/lib" --add-modules javafx.controls,javafx.fxml
     ```
   - Example:
     ```
     --module-path "/path/to/javafx-sdk-17/lib" --add-modules javafx.controls,javafx.fxml
     ```
   - Click `Apply` and then `Close`.

#### 2.3 Add Project Dependencies

1. **Locate the `lib` Folder**:
   - In the project directory, navigate to the `lib` folder.
   - Confirm it contains dependencies like Hibernate JARs (e.g., `hibernate-core.jar`), Oracle JDBC JARs (e.g., `ojdbc8.jar`), and any other required libraries.
2. **Add Dependencies to the Classpath**:
   - In Eclipse, right-click the `torquetitansapp` project in the Project Explorer.
   - Select `Properties`.
   - Go to `Java Build Path`.
   - Select the `Classpath` tab.
   - Click `Add External JARs`.
   - Navigate to the `lib` folder in the project directory.
   - Select all JAR files and click `Open`.
   - Click `Apply and Close` to save the changes.
3. **Verify Dependencies**:
   - Expand the project in the Project Explorer.
   - Under `Referenced Libraries` (or similar), ensure the added JARs (e.g., `hibernate-core.jar`, `ojdbc8.jar`) are listed.

### Step 3: Set Up the Database

This step configures the Oracle database required for the app. Detailed instructions are provided in a separate page.

#### 3.1 Follow the Database Setup Guide

1. **Open the Database Setup Page**:
   - Refer to the [Database Setup](Database-Setup) page in the wiki.
2. **Complete the Database Setup Steps**:
   - Follow the instructions to:
     - Connect to the database via VPN.
     - Run the SQL scripts from the `Backend Code` folder to create tables, procedures, and packages.
     - Verify the database setup by checking for tables, sample data, and test users.
     - Update the Hibernate configuration file (`hibernate.cfg.xml`) with your database credentials.
3. **Verify Database Connectivity**:
   - After completing the database setup, ensure the application can connect to the database:
     - If errors occur when running the app (e.g., connection failures), revisit the [Database Setup](Database-Setup) page to troubleshoot.

### Step 4: Run the Application

This step launches the application and tests the login functionality.

#### 4.1 Build the Project

1. **Clean the Project**:
   - In Eclipse, go to the menu: `Project > Clean`.
   - In the dialog, select the `torquetitansapp` project.
   - Click `Clean` to remove old build artifacts.
2. **Build the Project**:
   - Eclipse should automatically build the project after cleaning.
   - If automatic building is disabled, go to `Project > Build Project`.
3. **Check for Build Errors**:
   - Open the `Problems` view in Eclipse (usually at the bottom).
   - Ensure there are no errors related to the project (e.g., missing dependencies, syntax errors).
   - If errors exist, resolve them (e.g., re-add missing JARs, fix code issues).

#### 4.2 Run the Main Class

1. **Locate the Main Class**:
   - In the Project Explorer, navigate to `src/com/java/com/vehiclemaintenance/`.
   - Find the `Main.java` file.
2. **Run the Application**:
   - Right-click `Main.java` in the Project Explorer.
   - Select `Run As > Java Application`.
   - Eclipse will compile and launch the application.
3. **Verify Application Launch**:
   - The application should start, displaying the login screen.
   - If the application fails to launch (e.g., JavaFX errors), revisit Step 2.2 to ensure JavaFX is configured correctly.

#### 4.3 Log In to the Application

1. **Use Test Credentials**:
   - On the login screen, enter the username and password for a test user.
   - Refer to the [Testing Instructions](Testing-Instructions) page for credentials:
     - **Admin**: Username: `john_admin`
     - **Mechanics**: Username: `jane`, `alice`, or `bob_mech`
   - Passwords are set in the database (see [Database Setup](Database-Setup) for details).
   - Example:
     - Username: `john_admin`
     - Password: (as set in the database, e.g., `admin123`)
2. **Log In**:
   - Click the login button (likely labeled “Login” or styled as a green button).
   - The application should authenticate the user and load the appropriate dashboard:
     - For `john_admin`, the Admin Dashboard should load.
     - For `jane`, `alice`, or `bob_mech`, the Mechanic Dashboard should load.
3. **Troubleshoot Login Issues**:
   - If login fails, check the following:
     - Ensure the database is running and accessible (VPN is connected).
     - Verify the test users exist in the `USERS` table (see [Database Setup](Database-Setup)).
     - Check the Hibernate configuration for correct credentials (see [Database Setup](Database-Setup)).

## Next Steps

- If you encounter issues during setup, refer to the [Troubleshooting](Troubleshooting) page for common problems and solutions.
- To test the application’s functionality, follow the scenarios outlined in the [Testing Instructions](Testing-Instructions) page.
- For an overview of the app’s features, see the [Features](Features) page.