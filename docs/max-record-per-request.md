# Feature: Max Record per Request

---

## 1. Description
The **Max Record per Request** setting defines the **maximum number of records** the system should fetch from the data source (Mongo, API, or Bucket) in a single request.  
It acts as a **performance safeguard** to prevent overloading the system or the user interface.

---

![alt text](image-6.png)

## 2. Options
- **Numeric value** (e.g., 50, 100, 500, 1000).  
- **No dropdown** → user must manually enter a number based on expected data volume.  

---

## 3. Usage
- Controls **pagination** and **response size**.  
- Prevents the **UI from slowing down** due to too many records being loaded at once.  
- Works alongside **Load More functionality** (if not hidden).  

**Examples:**  
- If set to **100**, only 100 records are fetched per API/database call.  
- If more data exists, the user must use **Load More** (if enabled) to fetch additional chunks.  

---

## 4. System Behavior
- At **view load**, the system will cap the results to the defined number.  
- If **Max Record per Request = 0 or left empty** → default system value applies.  
- If combined with **Default Search = true** → it will auto-fetch up to the maximum allowed records on startup.  
- If combined with **Hide Load More = true** → the user cannot fetch beyond the max set here.  

---

## 5. Best Practices
- For **high-traffic or large datasets**, set lower values (**50–100**).  
- For **reporting or back-office dashboards**, higher values (**500–1000**) may be acceptable.  
- Always **test performance** with real data volumes before finalizing.  
- If users need **all data for exports**, provide an **Export button** instead of allowing unlimited loads.  
