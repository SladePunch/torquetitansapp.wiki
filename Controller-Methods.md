## `AdminDashboardController`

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

## `MechanicDashboardController`

- `initialize()`: Loads pending/ongoing and completed tasks for the logged-in mechanic.
- `markAsOngoing()`: Marks a selected task as "Ongoing".
- `markAsComplete()`: Marks a selected task as "Completed".
- `logout()`: Logs out the mechanic and returns to the login screen.