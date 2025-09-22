# Feature: Designation ID

---

## 1. Description
The **Designation ID** defines which role or user level the view applies to.  
It helps in controlling **who can see or interact** with this view, based on their position in the organization (e.g., Field Officer, Manager, Cluster Head).

---

![alt text](image-1.png)

## 2. Options
**Dropdown selection** with typical values:
- User ID
- Designation ID within organization hierarchy
- Roles like:
  - Field Officer
  - CSO
  - Manager
  - Cluster
  - Division
---

## 3. Usage
- **Controls data access**  
  - A Field Officer might see only their assigned cases.  
  - A Cluster Head might see aggregated data for their whole cluster.  

- **Controls UI behavior**  
  - Filters, buttons, or actions may be hidden/shown depending on the designation.  

- **Ensures segregation**  
  - Sensitive data is not exposed to unauthorized roles.  

---

## 4. System Behavior
- On login, the system fetches the user’s **Designation ID**.  
- It checks if a corresponding view exists.  
- Only **eligible views** load for that user.  

If the **Designation ID is changed** in the config:  
- Different sets of users will start or stop seeing the view.  
- Linked configurations (like branch restrictions) will automatically adjust.  

---

## 5. Best Practices
- Maintain consistent mapping between **Designation IDs** and job roles.  
- Avoid assigning the same view to multiple unrelated designations — it causes confusion in reporting.  
- Always **test access by logging in** as different roles to confirm correct visibility.  
