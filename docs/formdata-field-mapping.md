# Feature: Formdata Field Mapping

---

## 1. Description
The **Formdata Field Mapping** section defines **what data gets sent to the API** when it is triggered.  
It allows you to map **API request parameters** (form-data, headers, or payload fields) with either:  

- **Values from your system** (API fields), or  
- **Static values** (default fallback).  

This ensures the API receives the **correct information automatically** whenever the **Action Event** fires.  

---

![alt text](image-44.png)
![alt text](image-45.png)

## 2. Fields Explained
- **Formdata Field**  
  - The key/parameter name you want to send in the API request.  
  - Example: `amount`, `branchId`, `status`.  
  - Acts like the "header" or "payload field name."  

- **Formdata Value**  
  - Defines the **value source** for the field.  
  - Options:  
    - **Select API Field** → pull live data from the current record/view.  
    - **Static/Default value** → use a fixed value you set.  

- **Type**  
  - Declares the **data type** for the value.  
  - Common options:  
    - **Text** → string values (e.g., `"Approved"`)  
    - **Number** → numeric values (amounts, counts)  
    - **Boolean** → true/false  
    - **Date** → timestamps (e.g., `createdAt`, `updatedAt`)  
    - **JSON** → structured payload objects  

- **Default Value**  
  - A **backup value** if no data is available from the API Field.  
  - Example: If `branchId` is missing, use `"HQ001"`.  

- **+ / – Buttons**  
  - **+** → Add another mapping row.  
  - **–** → Remove a mapping row.  
  - Allows configuration of **multiple parameters** for the same API call.  

---

## 3. System Behavior
- On triggering the **Action Event**, the system builds the **request payload** using these mappings.  
- Each **Formdata Field** → filled with value from **Formdata Value**.  
- If no value is found → falls back to **Default Value**.  
- The final request respects the selected **Type** (*string, number, JSON, etc.*).  
- Works for both **internal APIs (With Base URL)** and **external APIs (Without Base URL)**.  

---

## 4. Example Use Cases
- **Rule: If petty cash > 10,000 → trigger alert API**  
  - Formdata Field = `amount`  
  - Formdata Value = `PettyCashValue` (API field)  
  - Type = `Number`  
  - Default Value = `0`  

- **Mass Update event → push data to ERP**  
  - Formdata Field = `status`  
  - Formdata Value = `RecordStatus`  
  - Type = `Text`  
  - Default Value = `Pending`  

---

## 5. Best Practices
- Always map **critical fields** (like IDs, amounts, status) to API Fields.  
- Use **Default Values** to avoid broken payloads.  
- Match **Type carefully** with what the external API expects.  
- Keep mappings **minimal** — don’t overload API with unnecessary parameters.  
- For **JSON payloads**, test formatting with sample API calls.  
