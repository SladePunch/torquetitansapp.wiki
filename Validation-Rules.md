## Adding a Customer (`AdminDashboardController.addCustomer`)

- **Name**: Must not be empty.
- **Email**: Must be in a valid email format (e.g., `example@domain.com`).
  - Regex: `^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$`
- **Phone Number**: Must contain at least 10 digits.
  - Non-digit characters (e.g., `-`, `(`, `)`, spaces) are stripped before validation.
  - Regex (after stripping): `\d{10,}`

## Editing a Customer (`AdminDashboardController.editCustomer`)

- Same validation rules as adding a customer apply to name, email, and phone number fields.

## Adding a Vehicle (`AdminDashboardController.addVehicle`)

- **Make**: Must not be empty.
- **Model**: Must not be empty.
- **Year**: Must be exactly 4 digits (e.g., `2023`).
  - Regex: `^\d{4}$`
- **License Plate**: Must not be empty.

## Editing a Vehicle (`AdminDashboardController.editVehicle`)

- Same validation rules as adding a vehicle apply to make, model, year, and license plate fields.