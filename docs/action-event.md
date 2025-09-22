# Feature: Action Event (within Add API)

---

## 1. Description
The **Action Event** defines **when the mapped API should be triggered**.  
It links a specific **user action or system event** (like *Save, Mass Update, or Rule execution*) to the API call.  

---

![alt text](image-40.png)
![alt text](image-41.png)

## 2. Options
Typical events include:  

- **On Save** → API is triggered when a **record is saved**.  
  - Example: Call an **audit API** to log transaction details.  

- **On Mass Update** → API is triggered when **multiple records** are updated at once.  
  - Example: Push **bulk updates** to a downstream system.  

- **On Rule Match** → API is triggered when **conditions in a rule/group are satisfied**.  
  - Example: If `petty cash > 10,000`, call API to notify finance.  

- **On Disable Edit** → Trigger API when a rule **disables editing** of a record.  
  - Example: Send alert to admin that record is locked.  

- **Other events** → Can be configured depending on system setup.  

---

## 3. System Behavior
- The system **listens for the selected event**.  
- When that event occurs:  
  1. The **API request** is built (based on Form Data/JSON mapping).  
  2. The **API is executed automatically**.  
- Multiple APIs can be tied to the **same Action Event**.  
  - Example: *On Save* → one API updates DB, another sends notification.  

---

## 4. Usage Examples
- **Save + Audit API** → Record every transaction in an **external audit system**.  
- **Mass Update + Sync API** → Update **warehouse DB** when multiple stock records are modified.  
- **Rule Match + Alert API** → Notify **compliance team** if suspicious conditions are met.  
- **Disable Edit + Log API** → Create an **audit log** when editing rights are restricted.  

---

## 5. Best Practices
- Use **granular events** (*Rule Match vs Save*) to avoid unnecessary API calls.  
- Keep **API mappings separate per event** for clarity.  
- Always **test event triggers** in staging before production.  
- Ensure **idempotency** → APIs should handle being called multiple times safely.  
