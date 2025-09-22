# Feature: Check Data With

---

## 1. Description
The **Check Data With** setting defines **which version of the data** should be used when evaluating the condition.  
It ensures the rule can compare against either the **current stored record**, the **incoming update**, or **system dates**.  

---

![s](image-35.png)
![alt text](image-34.png)

## 2. Options
- **Current Data** → Uses the value already stored in the **database (source of truth)**.  
- **Update Data** → Uses the new value coming in from the **update payload (before commit)**.  
- **Current Date** → Uses the **system’s current date** at runtime.  
- **Updated Date** → Uses the record’s **UpdatedAt timestamp**.  
- **Select API Field** → Compares with another field from the **payload**.  

---

## 3. Usage
- **Current Data:**  
  - Prevent changes if the record is already finalized.  
  - Example: *Disable edit if status in DB = Finalized*.  

- **Update Data:**  
  - Validate new values **before saving**.  
  - Example: *Show warning if newAmount > 10000*.  

- **Current Date:**  
  - Compare deadlines or expiry dates.  
  - Example: *Alert if dueDate < currentDate*.  

- **Updated Date:**  
  - Track how fresh the record is.  
  - Example: *Allow action only if UpdatedAt is within last 24 hours*.  

- **API Field comparison:**  
  - Cross-check between two fields.  
  - Example: *loanAmount > approvedLimit*.  

---

## 4. System Behavior
- The rule engine **picks the selected dataset/date** as the **reference point for comparison**.  

- **If Current Data is used:**  
  - Comparison is done on **persisted data**.  

- **If Update Data is used:**  
  - Comparison is done on the **new payload before commit**.  

- **If date checks are selected:**  
  - The system fetches the date value and compares it with **condition value/operators**.  

- **If misconfigured** (wrong field path or empty data):  
  - The rule will **fail silently**.  

---

## 5. Best Practices
- Use **Current Data** when validating the record’s **existing status** (prevent double updates, enforce immutability).  
- Use **Update Data** for **input validation rules before committing**.  
- Always **normalize date formats** when using **Current Date / Updated Date** to avoid mismatch errors.  
- For **cross-field checks**, make sure both fields are in the same **payload level** (avoid comparing nested vs. top-level fields incorrectly).  
