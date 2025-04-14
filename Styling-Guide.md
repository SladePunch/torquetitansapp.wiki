# Styling Guide

The **Vehicle Maintenance App** uses a custom CSS stylesheet (`styles.css`) to style its JavaFX UI. This guide provides an overview of the styling conventions and color schemes.

## CSS File Location
The stylesheet is located at `src/main/resources/css/styles.css` and is loaded programmatically in `Main.java`.

## General Styles

### Root
- Background: Linear gradient from `#1e3c72` (dark blue) to `#2a5298` (lighter blue).
- Font: "Segoe UI" or "Arial", sans-serif.

### Labels
- Default: White text (`#ffffff`), bold, 16px.
- Title Labels: White text, bold, 28px, with a subtle drop shadow.
- Error Labels: Red text (`#ff4444`), bold, 14px.

### Text Fields
- Background: White (`#ffffff`).
- Border: Dark blue (`#1e3c72`), 2px, rounded (10px).
- Text: Dark blue (`#1e3c72`).
- Focused: Thicker border (3px), lighter blue (`#2a5298`), with a glow effect.

### Tables
- Background: Light blue (`#E0F2FE`).
- Odd Rows: Slightly darker light blue (`#BFDBFE`).
- Hover: `#BAE6FD`.
- Selected: `#93C5FD`.
- Column Headers: Gradient from `#2a5298` to `#1e3c72`, white text.

## Button Styles
Buttons are color-coded for better usability:

| Button            | Color (Gradient)          | Hover Gradient           | Pressed Gradient         |
|-------------------|---------------------------|--------------------------|--------------------------|
| **Default**       | Dark Blue (`#2a5298` to `#1e3c72`) | `#3b6db0` to `#2a5298` | `#1e3c72` to `#2a5298` |
| **Login**         | Green (`#34D399` to `#10B981`)     | `#6EE7B7` to `#34D399` | `#10B981` to `#34D399` |
| **Logout**        | Red (`#FF6B6B` to `#EF4444`)       | `#FCA5A5` to `#FF6B6B` | `#EF4444` to `#FF6B6B` |
| **Add Customer**  | Blue (`#60A5FA` to `#3B82F6`)      | `#93C5FD` to `#60A5FA` | `#3B82F6` to `#60A5FA` |
| **Add Vehicle**   | Amber (`#FBBF24` to `#F59E0B`)     | `#FCD34D` to `#FBBF24` | `#F59E0B` to `#FBBF24` |
| **Mark as Ongoing** | Purple (`#A78BFA` to `#8B5CF6`)  | `#C4B5FD` to `#A78BFA` | `#8B5CF6` to `#A78BFA` |
| **Mark as Complete** | Teal (`#2DD4BF` to `#14B8A6`)   | `#5EEAD4` to `#2DD4BF` | `#14B8A6` to `#2DD4BF` |

### Button CSS Selectors
- Default: `.button`
- Login: `.button.login`
- Logout: `.button.logout`
- Add Customer: `.button.add-customer`
- Add Vehicle: `.button.add-vehicle`
- Mark as Ongoing: `.button.mark-ongoing`
- Mark as Complete: `.button.mark-complete`

### Button Effects
- **Hover**: Scales up slightly (1.05x), with a stronger drop shadow.
- **Pressed**: Scales down slightly (0.95x), reverses the gradient.

## Dashboard-Specific Styles
- **Login Pane (`#loginPane`)**: Semi-transparent white background (`rgba(255, 255, 255, 0.1)`), rounded corners, white border.
- **Admin Pane (`#adminPane`)**: Similar to Login Pane, with 20px padding.
- **Mechanic Pane (`#mechanicPane`)**: Similar to Login Pane, with 20px padding.

## Modifying Styles
To customize the styles:
1. Open `src/main/resources/css/styles.css`.
2. Modify the desired rules (e.g., change colors, adjust padding).
3. Save and rerun the application.

---
*Last updated: April 14, 2025*