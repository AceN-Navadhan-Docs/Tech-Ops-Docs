# Feature: View Type

---

## 1. Description
The **View Type** defines the **structural behavior** of the view — how data is presented, related, or aggregated.  
It controls whether the view is a **standalone listing**, a **child of another view**, a **summary aggregation**, or a **form** for input/update.

---

![alt text](image-15.png)
![alt text](image-16.png)

## 2. Options
- **Normal View** → Standard view showing records in **tabular/list format**.  
- **Child View** → A dependent view linked to a **parent**, showing related records (e.g., transactions under a household).  
- **Aggregated View** → Groups and summarizes data based on defined columns (e.g., sum of amounts per branch).  
- **Form View** → Collects or edits **input data**; often used for creating/updating records.  

---

## 3. Usage
- **Normal View:**  
  - Used for everyday **record listings** (e.g., customer cases, payment records).  

- **Child View:**  
  - Used when you need a **drill-down into details**.  
  - **Example:** Clicking on a household → opens child view of all members.  

- **Aggregated View:**  
  - Used for **reports/dashboards** where you want totals, counts, or averages instead of raw records.  
  - **Example:** Aggregating petty cash transactions by branch.  

- **Form View:**  
  - Used to collect **input** (new application, deposit form) or **update existing records**.  

---

## 4. System Behavior
- Switching **View Type** fundamentally changes how data is **fetched** and **rendered**.  

- **If Child View is selected:**  
  - The system expects a **mapping with parent view** (through keys like `HouseholdID`, `ProductID`, etc.).  

- **If Aggregated View is selected:**  
  - The system requires **grouping rules** (defined in **Aggregated Column Mapping**).  

- **If Form View is selected:**  
  - The system displays **input fields** instead of just read-only data.  

---

## 5. Best Practices
- Use **Normal Views** for most **operational workflows**.  
- Use **Child Views** to avoid clutter and keep related data accessible only when needed.  
- Use **Aggregated Views** for **higher-level reporting** instead of exporting raw data every time.  
- Use **Form Views** only where **user input/update** is expected — avoid mixing listing + form in the same view to keep UX clean.  
