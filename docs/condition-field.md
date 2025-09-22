# Feature: Condition Field

---

## 1. Description
The **Condition Field** is the **data element** (column, API field, or form field) you want to apply a rule on.  
It tells the system **which part of the data** should be checked when evaluating the condition.  

---

![alt text](image-29.png)

## 2. Options
- **Dropdown list of available fields** from:  
  - **Payload** (data coming from API response).  
  - **Database / Mongo fields** (stored values).  
  - **Form fields** (user input fields in a Form View).  

Field names are shown as per the **source structure** (e.g., `status`, `updatedAt`, `loanAmount`).  

---

## 3. Usage
- Select the field that will be **compared against a value** using an operator.  
  - **Example:** `status = Active`.  

- Can be combined with **multiple conditions** in the same rule.  
  - **Example:** `status = Active AND branch = Delhi`.  

- Used in scenarios like:  
  - **Disabling Edit** → If `status = Finalized`.  
  - **Alert rules** → If `amount > 10000`.  
  - **Existence check** → If `documentId` exists.  

---

## 4. System Behavior
- The rule engine will **read the selected field** from the chosen dataset (payload/update/current DB).  

- **If the field is missing or not mapped correctly:**  
  - The condition will **not evaluate properly**, and the rule will always fail.  

- **If multiple condition fields are added** (using the **+ button**):  
  - Each becomes part of the same **AND group**.  

---

## 5. Best Practices
- Always **double-check** that the field name matches the source payload (especially if nested like `payload.data.status`).  
- Use **consistent naming** across rules to avoid confusion.  
- For **date-based checks**, prefer standardized fields (`createdAt`, `updatedAt`).  
- If a field is **optional in the payload**, combine with the **“Exists” operator** to avoid errors.  