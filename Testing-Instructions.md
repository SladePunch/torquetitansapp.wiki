## Test Users

- **Admin**:
  - Username: `john_admin`
  - Password: `password123`
- **Mechanics**:
  - Username: `jane_mech`, `alice_mech`, or `bob_mech`
  - Password: `password`

## Test Scenarios

### Admin Dashboard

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

### Mechanic Dashboard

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