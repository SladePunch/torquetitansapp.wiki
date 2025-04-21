# Troubleshooting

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