# Feature: Hide Load More

---

## 1. Description
The **Hide Load More** option controls whether the **“Load More”** button is visible in the view.  
The “Load More” button normally lets users fetch the next set of records beyond the initial batch defined by **Max Record per Request**.

---

![alt text](image-7.png)
![alt text](image-8.png)

## 2. Options
- **true** → The Load More button is **hidden**. Users can only see the initial set of records.  
- **false** → The Load More button is **visible**, and users can fetch additional records.  

---

## 3. Usage
- **true (hidden):**  
  - Used when the view is designed to show only a **limited dataset** (e.g., top 100 cases, final-stage data).  
  - Useful in **dashboards or summary views** where users don’t need to scroll through all records.  

- **false (visible):**  
  - Used when users need to progressively explore more records (e.g., transaction history, large lists).  

---

## 4. System Behavior
- **If set to true:**  
  - The system fetches records only up to the **Max Record per Request** limit.  
  - No option is shown to fetch additional data.  

- **If set to false:**  
  - After the initial records load, a **Load More button** is displayed.  
  - Clicking it fetches the **next batch** until no more records remain.  

---

## 5. Best Practices
- Use **true** for:  
  - Views with **summaries, dashboards, or stage-completed data** (final stage where no further processing is allowed).  
  - Situations where **performance is critical** and only a snapshot is required.  

- Use **false** for:  
  - **Operational screens** where users must scroll through large datasets.  

⚡ Always balance this setting with **Max Record per Request** to avoid performance bottlenecks.  
