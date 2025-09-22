# Feature: Data From Different View

---

## 1. Description
The **Data From Different View** setting allows you to **reuse the dataset of another view** instead of configuring a fresh data source.  
It enables **modular configurations** where one view can serve as the base, and others can consume its data with different filters, layouts, or conditions.

---

![alt text](image-17.png)

## 2. Options
- **Dropdown selection** → Pick from already created views.  
- **If left empty** → The view uses its own defined data source (Mongo/API/Bucket).  

---

## 3. Usage
- Useful when multiple views need to show **variations of the same data**.  

**Example:**  
- A **Normal View** for all transactions.  
- A **Child View** pulling from it but filtered to only show “Reversal” cases.  
  - _Source: Call with Ankur and 1 other (1)_  

- Helpful for **consistency** — ensures all related views are based on the same underlying dataset.  
- Reduces **duplication of configuration** (don’t need to redefine payload paths, conditions, etc. multiple times).  

---

## 4. System Behavior
- **If configured:**  
  - The system will **inherit data** from the selected view.  
  - Only additional filters or UI-level changes will apply here.  

- **If not configured:**  
  - The view will use its own direct source (**Mongo/API/Bucket**).  

⚠️ Changes in the **base view** (like payload structure or conditions) may impact all dependent views.  

---

## 5. Best Practices
- Use for **child/detail views** to keep data consistent with the parent.  
- Avoid creating long **dependency chains** (*View A → View B → View C*), as debugging becomes harder.  
- Always **document dependencies** so it’s clear which views rely on a base view.  
- After updating the base view, **test all dependent views** to ensure they still work correctly.  
