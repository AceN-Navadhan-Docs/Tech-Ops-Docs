# Feature: Field & Value (with + / – option)

---

## 1. Description
The **Field & Value** section allows you to define **direct mappings or conditions** by pairing a specific field with a fixed value (or multiple values).  
It’s different from **Condition Field + Operator + Condition Value**, because here you’re explicitly **setting field-value combinations** that the system should check or enforce.  

---

![alt text](image-36.png)

## 2. Options
- **Field** → Dropdown of available fields (from **API / DB / form**).  
- **Value** → Manual input for the expected value.  
- **+ Button** → Add another field-value pair.  
- **– Button / X** → Remove a field-value pair.  

---

## 3. Usage
- Use when you need **multiple fixed conditions** in the same rule.  

**Example:**  
- `Field = branch, Value = Delhi`  
- `Field = status, Value = Active`  

- Helpful for **multi-value checks** without writing multiple rules.  

- Can be used in **validation or UI restrictions**:  
  - Example: *Disable edit if (branch = Delhi AND status = Finalized)*.  

---

## 4. System Behavior
- Each **field-value pair** is evaluated with **AND logic** unless grouped separately.  
- If multiple pairs are added with **+**, **all must be satisfied** for the rule to pass.  
- If a pair is removed (**–**), the condition is dropped immediately.  
- **Incorrect mapping** (wrong field name or mismatched value type) will cause the condition to **always fail**.  

---

## 5. Best Practices
- Use for **simple, fixed checks** rather than dynamic comparisons.  
- Keep **field-value pairs short and clear** to avoid confusion with the main condition block.  
- For **multiple branches/values**, use **multiple values in the same field** instead of duplicating conditions.  
  - Example: `Field = branch, Value = Delhi, Mumbai, Kolkata`.  
- **Document these mappings clearly** since they often represent **business rules**.  
