# Feature: Select Payload From

---

## 1. Description
The **Select Payload From** field decides the **data source** from which the view will fetch information.  
It defines whether the system pulls data from a **database**, an **API**, or a **storage bucket**.

---
![alt text](image-3.png)
![alt text](image-2.png)

## 2. Options
- **Mongo** → Fetch data directly from **MongoDB**.  
- **API** → Fetch data from an **API endpoint** (internal or external).  
- **Bucket** → Fetch data from a **storage bucket** (e.g., S3 or file-based data source).  

---

## 3. Usage
- Choose **Mongo** if data is already stored in your application database.  
- Choose **API** when the view must get **real-time** or **external system data**.  
- Choose **Bucket** when handling **large static/dump data** like reports, logs, or archived transactions.  

---

## 4. System Behavior
- The system will call the **selected source** whenever the view loads.  

**If API is selected:**  
- It will hit the configured **API endpoint**.  
- Supports **GET (fetch)** and **POST (payload with filters)**.  

**If Mongo is selected:**  
- It will query the **MongoDB collection** with applied filters/conditions.  

**If Bucket is selected:**  
- It will read the **file/object** from storage.  
- Then parse the payload into the view.  

⚡ Changing this option changes the **entire data pipeline** for the view.  

---

## 5. Best Practices
- Use **Mongo** for core operational data (fastest, most stable).  
- Use **API** for real-time updates from external systems.  
- Use **Bucket** for archival or heavy batch data.  
- Always confirm the **payload structure** matches what the view expects (e.g., column names, data format).  