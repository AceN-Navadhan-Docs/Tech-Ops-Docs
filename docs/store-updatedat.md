# Feature: Store UpdatedAt

---

## 1. Description
The **Store UpdatedAt** option decides whether the system should track and store the **timestamp** of when a record was last updated.  
It provides an **audit trail** for modifications and helps in sorting, filtering, and reporting.

---

![alt text](image-12.png)
![alt text](image-11.png)

## 2. Options
- **true / yes** → Store the `UpdatedAt` timestamp for each record.  
- **false / no** → Do not store update timestamps.  

---

## 3. Usage
- **true (enabled):**  
  - Use when you need to monitor when records were modified.  
  - Useful for **compliance**, **debugging**, or **time-sensitive workflows** (e.g., “last updated within 24 hrs”).  

- **false (disabled):**  
  - Use for **static datasets** where update history is not important (e.g., archived records, read-only views).  

---

## 4. System Behavior
- **If set to true:**  
  - Every **update event** automatically saves the **current timestamp** into the record.  
  - Users can **sort/filter** records by “last updated”.  

- **If set to false:**  
  - The system **ignores update timestamps**, and records won’t display any last-modified info.  

---

## 5. Best Practices
- Always enable (**true**) for **operational views** where records are frequently edited.  
- Disable (**false**) only for **static/archival data** to reduce storage overhead.  
- Combine with **Store CreatedAt** to get a complete **lifecycle history** of records.  
