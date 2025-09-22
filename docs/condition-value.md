# Feature: Condition Value

---

## 1. Description
The **Condition Value** is the **target value** that the system compares against the selected **Condition Field**, using the chosen **Operator**.  
It represents the **threshold, reference, or expected data** for rule evaluation.  

---

![alt text](image-33.png)

## 2. Options
- **Static Value** → Manually entered (e.g., `10000`, `Finalized`, `Delhi`).  
- **Dynamic Value** → Pulled from another field in the **payload, API, or form**.  
- **Date-based Values** → Can be paired with operators (e.g., compare with **Current Date** or `UpdatedAt`).  

---

## 3. Usage
- Combine with **Condition Field + Operator** to form a complete rule:  
  - `status = Finalized`  
  - `amount > 5000`  
  - `loanTenure <= 12`  

- Can be used in **UI actions**:  
  - Disable edit if `status = Finalized`.  
  - Show alert if `amount > 10000`.  

- Supports **multiple condition values** (using the **+ button**).  
  - Example: `branch = Delhi OR branch = Mumbai`.  

---

## 4. System Behavior
- The system compares the **field’s value** against the **condition value**:  
  - If **true** → the rule is satisfied, and its **action** (disable edit, alert, color-code) is triggered.  
  - If **false** → the rule is ignored for that record.  

- If **no value** is provided:  
  - Rules relying on operators like `=` or `>` will not work correctly.  

- With the **Exists operator** → the **Condition Value is ignored**, since only **field presence** is checked.  

---

## 5. Best Practices
- Use **consistent formats** for values:  
  - **Dates** → standardize to ISO or system-supported format.  
  - **Numbers** → ensure no **string vs. numeric mismatches**.  

- For **multi-branch or multi-status rules**, prefer adding **multiple values** instead of creating separate rules.  

- Always **test edge cases** (e.g., `amount = 0`, empty strings, null values).  

- Avoid **hardcoding values** that may change frequently.  
  - Instead, use **config-driven thresholds** for limits.  
