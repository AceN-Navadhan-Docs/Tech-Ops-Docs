# Feature: Store CreatedAt

---

## 1. Description
The **Store CreatedAt** option decides whether the system should record the **timestamp** of when a record was first created.  
It helps in identifying the **age of records**, tracking when they entered the system, and supporting **time-based reporting**.

---

![alt text](image-14.png)
![alt text](image-13.png)

## 2. Options
- **true / yes** → Store the `CreatedAt` timestamp for each record.  
- **false / no** → Do not store creation timestamps.  

---

## 3. Usage
- **true (enabled):**  
  - Commonly used in **transactional views** (e.g., loan applications, deposits, reversal requests) to know exactly when data was created.  
  - Useful for **compliance** and **audits** where record origination time matters.  

- **false (disabled):**  
  - For **temporary** or **reference-only views** where creation time is irrelevant (e.g., aggregated dashboards).  

---

## 4. System Behavior
- **If set to true:**  
  - The system automatically stores the timestamp the moment a new record is **inserted**.  
  - This timestamp can be displayed as a **column** in the view or used in **filters** (e.g., *“Show only today’s created records”*).  

- **If set to false:**  
  - No creation timestamp is tracked.  
  - Reports or filters based on **creation date** will not be possible.  

---

## 5. Best Practices
- Always enable (**true**) for **operational workflows** where tracking lifecycle events is required.  
- Use (**false**) only when dealing with **derived/aggregated views** where original creation time doesn’t add value.  
- Combine with **Store UpdatedAt** for a complete **audit trail** (*Created vs. Updated*).  
