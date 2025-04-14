
**Instructions**:
- Replace `https://github.com/your-username/vehicle-maintenance-app.git` with your repository URL.
- Adjust the database setup instructions if you’re using a different database (e.g., PostgreSQL).
- Update the default credentials if they differ in your implementation.

---

### 3. Usage Page (`Usage.md`)
This page explains how to use the app as an Admin or Mechanic.

```markdown
# Usage

The **Vehicle Maintenance App** provides two user roles: **Administrator** and **Mechanic**. This guide explains how to use the app for each role.

## Logging In
1. Launch the application.
2. On the **Login** screen, enter your username and password:
   - **Admin**: Username: `admin`, Password: `admin123`
   - **Mechanic**: Username: `mechanic`, Password: `mech123`
3. Click the green **Login** button.

If the credentials are incorrect, an error message will appear in red below the login fields.

## Admin Dashboard
The Admin Dashboard is designed for managing customers, vehicles, and service tasks.

### Services and Jobs Tab
- **Current Jobs Table**: Displays ongoing and pending jobs with columns for Customer, Vehicle (Plate), Service Type, Status, and Mechanic.
- **Recently Completed Services Table**: Shows completed services with Service ID, Vehicle (Plate), Service Type, Mechanic, and Date.
- **Statistics**: Displays "Total Services Completed" and "Most Requested Service" at the bottom.
- **Refresh Button**: Updates the tables with the latest data.
- **Logout Button**: Logs out and returns to the Login screen (red button).

### Customers and Vehicles Tab
- **Customers Table**: Lists customers with Name, Email, Phone, and Vehicles count.
  - **Search Field**: Enter a name, email, or phone to filter the table.
  - **Clear Search Button**: Resets the search filter.
  - **Add Customer Button**: Opens a dialog to add a new customer (blue button).
  - **Edit Customer Button**: Edits the selected customer’s details.
  - **Delete Customer Button**: Deletes the selected customer.
- **Vehicles Table**: Lists vehicles with Vehicle ID, Make, Model, Year, and Plate.
  - **Add Vehicle Button**: Opens a dialog to add a new vehicle for the selected customer (amber button).
  - **Edit Vehicle Button**: Edits the selected vehicle’s details.
  - **Delete Vehicle Button**: Deletes the selected vehicle.
  - **Vehicle Details Area**: Displays details of the selected vehicle.
  - **Assign Mechanic**: Select a mechanic from the dropdown and click **Assign** to assign the selected vehicle to a mechanic.

## Mechanic Dashboard
The Mechanic Dashboard is designed for managing assigned tasks.

- **Welcome Label**: Displays "Welcome, [Mechanic Name]".
- **Pending/Ongoing Tasks Table**: Shows tasks with Customer, Vehicle (Plate), Service Type, and Status.
  - **Mark as Ongoing Button**: Marks the selected task as "Ongoing" (purple button).
  - **Mark as Complete Button**: Marks the selected task as "Complete" (teal button).
- **Completed Tasks Table**: Shows completed tasks with Customer, Vehicle (Plate), Service Type, and Date.
- **Logout Button**: Logs out and returns to the Login screen (red button).

## Color-Coded Buttons
- **Login**: Green
- **Logout**: Red
- **Add Customer**: Blue
- **Add Vehicle**: Amber
- **Mark as Ongoing**: Purple
- **Mark as Complete**: Teal
- Other buttons (e.g., Refresh, Edit, Delete): Dark Blue

---
*Last updated: April 14, 2025*