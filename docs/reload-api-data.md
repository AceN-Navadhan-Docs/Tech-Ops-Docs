# Feature: Reload API Data

---

## 1. Description
The **Reload API Data** option controls whether the system should **fetch fresh data from the API every time** the view is opened/reloaded, or rely on **cached/stored data**.  
It ensures that the view can be tuned for **real-time freshness** or **performance efficiency**, depending on the use case.

---

![alt text](image-24.png)
![alt text](image-23.png)

## 2. Options
- **Yes** → Always reload data from API when the view is accessed.  
- **No** → Do not reload every time; use cached or previously stored data unless explicitly refreshed.  

---

## 3. Usage
- **Yes (reload):**  
  - For **real-time workflows** (e.g., live transaction queues, reversal requests, payment approvals).  
  - Ensures users always see the **latest available data**.  

- **No (cached):**  
  - For **static or slow-changing datasets** (e.g., archived data, reference master tables).  
  - Reduces **load on APIs** and improves performance.  

---

## 4. System Behavior
- **If set to Yes:**  
  - Each time the view opens, a **fresh API call** is made.  
  - Users may experience slightly **slower load times** but will always see updated records.  

- **If set to No:**  
  - The system will show **locally stored/previously fetched data**.  
  - Data might become **stale** until a manual refresh or scheduled sync occurs.  

---

## 5. Best Practices
- Use **Yes** for **operational screens** where decisions depend on **real-time accuracy**.  
- Use **No** when data is **static** or updated periodically (to save API costs and improve load speed).  
- Clearly **communicate to users** if a view shows **live data** or **cached data**.  
- Combine with **Store UpdatedAt** so users know **how fresh the dataset is**.  
