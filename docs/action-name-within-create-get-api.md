# Feature: Action Name (within Create Get API)

---

## 1. Description
The **Action Name** is the label or identifier you assign to a **Get API** configuration.  
It does not change how the API is executed but helps you and other users recognize what this API does in the system.  

---

![alt text](image-47.png)

## 2. Purpose
- Makes it easy to identify and manage multiple Get APIs.  
- Appears in **configuration lists** and **logs** so you know which API was called.  
- Helps with troubleshooting (you can quickly track which fetch action failed).  

---

## 3. Usage Examples
- Fetching employee details → `GetEmployeeDetails_API`.  
- Validating user → `UserValidation_API`.  
- Loading branch data → `BranchMaster_Fetch`.  
- Pulling stock levels → `Inventory_Check_API`.  

---

## 4. System Behavior
- **Action Name is metadata only** → it does not affect the actual API request.  
- Multiple APIs can have different **Action Names** even if they point to the same URL (for different contexts).  
- Used in **logs** and **audit trails** to show which Get API executed.  

---

## 5. Best Practices
- Use **clear, descriptive names** (include purpose + API type).  
  - Example: `GetUserData_Validation`.  
- Avoid generic names like `Test` or `API1`.  
- Stick to a **consistent naming convention** across the system (e.g., prefix all with `Get_`).  
- If the API is tied to a view or rule, mention that in the name.  
  - Example: `GetBranchData_OnFormLoad`.  
