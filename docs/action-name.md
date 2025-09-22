# Feature: Action Name (within Add API)

---

## 1. Description
The **Action Name** is a **label** you assign to the API mapping.  
It does **not affect the API execution** itself, but it helps you and other users **identify what the API does** in the system.  

---

![alt text](image-42.png)

## 2. Purpose
- Acts as a **reference name** for the API configuration.  
- Useful when you have **multiple APIs** mapped under the same view/rule/event.  
- Appears in **lists/logs**, so admins know **which API was executed**.  

---

## 3. Usage Examples
- If the API is for **auditing** → `Audit_Save_API`.  
- If the API sends a **notification** → `Notify_SMS_API`.  
- If the API **locks records** → `Disable_Edit_Alert_API`.  
- If the API **pushes data** to another system → `ERP_Update_API`.  

---

## 4. System Behavior
- The **Action Name is only for identification** — it does **not change the API request**.  
- Multiple APIs can be created with different **Action Names** under the same **Action Event**.  
- When reviewing **logs or debugging**, the Action Name helps **track which API was triggered**.  

---

## 5. Best Practices
- Always use **clear, descriptive names** (not generic like `Test API`).  
- Include both the **purpose** and **event** in the name.  
  - Example: `Finance_Alert_OnRule` or `MassUpdate_StockSync`.  
- Avoid **spaces** — prefer **underscores** or **camelCase** for consistency.  
- Keep naming **consistent** across your system so it’s easier for other admins to follow.  
