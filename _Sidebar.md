
---

### Steps to Add the Wiki to GitHub
1. **Go to Your Repository**: Navigate to your GitHub repository (e.g., `https://github.com/your-username/vehicle-maintenance-app`).
2. **Access the Wiki**: Click on the "Wiki" tab at the top of the repository.
3. **Create the Home Page**:
   - Click "Create the first page" (if the Wiki is empty).
   - Copy the content from `Home.md` and paste it into the editor.
   - Save the page (it will be named "Home" by default).
4. **Add Other Pages**:
   - Click "New Page" in the Wiki sidebar.
   - Set the page title (e.g., "Getting-Started") and paste the corresponding Markdown content (e.g., `Getting-Started.md`).
   - Repeat for `Usage`, `Styling-Guide`, and `Troubleshooting`.
5. **Link Pages**: Ensure the links in the `Home` page (e.g., `[Getting Started](Getting-Started)`) match the page titles exactly.
6. **Publish**: Save each page to publish the Wiki.

---

### Optional: Add a Sidebar
GitHub Wikis support a `_Sidebar.md` file to create a custom sidebar for navigation. Here’s a simple sidebar:

#### `_Sidebar.md`
```markdown
- [Home](Home)
- [Getting Started](Getting-Started)
- [Usage](Usage)
- [Styling Guide](Styling-Guide)
- [Troubleshooting](Troubleshooting)