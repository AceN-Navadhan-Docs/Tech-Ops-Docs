# Feature: Commit Type

---

## 1. Description
The **Commit Type** setting defines how **data changes** (inserts/updates) are saved to the backend system.  
It controls whether the system commits **all changes at once** or allows **partial commits record by record**.

---

![alt text](image-25.png)
![alt text](image-26.png)

## 2. Options
- **Full Commit** → All changes are committed in one **batch transaction**.  
- **Partial Commit** → Only selected/valid records are committed, others are skipped.  

---

## 3. Usage
- **Full Commit:**  
  - Best when **data integrity** requires all records to be updated together.  
  - **Example:** Financial posting where either **all entries succeed or none do**.  

- **Partial Commit:**  
  - Best when **individual records** can succeed/fail independently.  
  - **Example:** Bulk updating customer statuses, where some records may have errors but others should still go through.  

---

## 4. System Behavior
- **If Full Commit:**  
  - The system will **validate all records**.  
  - If **any record fails** → the **entire commit is rolled back**.  

- **If Partial Commit:**  
  - The system commits **records one by one**.  
  - Failed records are **skipped with error logs**, while successful ones are updated.  

---

## 5. Best Practices
- Use **Full Commit** when **transaction consistency** is critical (e.g., loan disbursals, financial reconciliations).  
- Use **Partial Commit** for **bulk operations** where partial success is acceptable.  
- Always **log skipped/error records** so users can take corrective action.  
- Clearly **communicate commit type** to end-users so they know whether failures will block the whole batch.  
