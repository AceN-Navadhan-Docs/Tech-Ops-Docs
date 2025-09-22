# Feature: Get Data Response

---

## 1. Description
The **Get Data Response** setting tells the system how to interpret the **data returned** from the source (Mongo, API, or Bucket).  
Since different APIs/databases may structure their responses differently, this option ensures the view can correctly extract **usable records**.

---

![alt text](image-10.png)
![alt text](image-9.png)

## 2. Options
- **Column** → Data is returned in a **flat, column-based structure** (each field maps directly to a table column).  
- **Payload** → Data is wrapped in a **nested object/array** (e.g., `payload.data.records`). The system must extract the data before showing it.  

---

## 3. Usage
- Select **Column** if your source directly returns **tabular data**.  

  **Example:**  

  ```json
  [
    { "id": 1, "name": "John", "status": "Active" },
    { "id": 2, "name": "Sara", "status": "Closed" }
  ]
  ```

 - Select Payload if the data is nested inside another object.

    **Example:** 

    ```json
    { 
        "payload": { 
            "data": [ 
        { "id": 1, "name": "John", "status": "Active" } 
                    ] 
        } 
    }
    ```

---
## 4. System Behavior

If set to Column:

The system directly maps fields into view columns.

If set to Payload:

The system follows the payload path to extract data.

Example from transcript: using payload.data to skip wrappers and reach the actual records.

⚠️ If misconfigured, the view may show empty data even though the source is returning results.

---

## 5. Best Practices

Always check the API response format before selecting.

Use Column for simpler APIs/databases.

Use Payload when responses are nested and require path navigation.

Keep payload paths consistent across related views to avoid confusion.