# Troubleshooting

This page lists common issues you might encounter while setting up or using the **Vehicle Maintenance App**, along with their solutions.

## 1. CSS File Not Found
**Error**: `javafx.fxml.LoadException: Invalid resource: /css/styles.css not found on the classpath`

**Cause**: The CSS file (`styles.css`) is not in the correct location or not included in the build.

**Solution**:
1. Ensure `styles.css` is in `src/main/resources/css/`.
2. Verify the file path in `Main.java`:
   ```java
   scene.getStylesheets().add(getClass().getResource("/css/styles.css").toExternalForm());