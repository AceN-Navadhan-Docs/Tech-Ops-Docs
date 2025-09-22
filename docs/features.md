# Feature: View

A **View** is a configurable unit used to fetch, display, and manage data. Each view is identified by a unique **View Name**, which is used for linking, filtering, and organizing data across the system.

---

## 1. View Name

### Description
The **View Name** is a unique label assigned to a view. It serves as a reference point in all configurations, filters, conditions, and data operations related to that view.

![alt text](image.png)

### Options
- Free text input (must be unique)
- Should follow a consistent naming convention  
  Examples: `LoanCollectionView`, `PettyCash_Aggregated`
- Can include business or functional context (e.g., product type, team ID)

### Usage
- Appears in dropdowns for view selection
- Enables linking between views (e.g., parent-child views)
- Useful for identifying and maintaining configurations

### System Behavior
- Changing the view name only updates the label, not the underlying logic
- References to the old name (e.g., in linked views) must be updated manually
- All existing filters, API calls, and aggregations remain functional

### Best Practices
- Use descriptive and meaningful names  
  Example: `LoanRepayment_NormalView` instead of `View1`
- Follow a standard naming format: `Module_Function_Type`
- Avoid spaces and special characters  
  Use underscores or camelCase