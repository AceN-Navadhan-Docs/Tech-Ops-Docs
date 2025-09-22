# Feature: Default Search

---

## 1. Description
The **Default Search** setting defines whether a search/filter is automatically applied when the view loads.  
It controls if the user immediately sees **filtered results**, or an **empty view** until they manually search.

---

![alt text](image-5.png)
![alt text](image-4.png)

## 2. Options
- **true** → Default search is **enabled**. The view auto-applies a pre-configured search condition when opened.  
- **false** → Default search is **disabled**. The view opens blank (or with all records, depending on setup) and requires manual input.  

---

## 3. Usage
- **true (auto-search):**  
  - Useful for workflows where users expect to see records right away (e.g., today’s pending cases, assigned tasks).  

- **false (manual search):**  
  - Useful when datasets are **large** and loading all records upfront could slow performance.  
  - Helpful when users always need to apply their own filters (e.g., searching by account number).  

---

## 4. System Behavior
- **If set to true:**  
  - The system automatically executes the **default filter/query** on load.  
  - Results are displayed instantly without user input.  

- **If set to false:**  
  - The view will remain empty (or show minimal data).  
  - The user must trigger **search manually** to load records.  

---

## 5. Best Practices
- Use **true** for **small or frequently used views** where preloaded data improves efficiency.  
- Use **false** for **large datasets** to reduce load time and server strain.  
- Combine with **Max Record per Request** for optimal performance (auto-search + record limit).  