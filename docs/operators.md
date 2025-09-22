# Feature: Operators

---

## 1. Description
The **Operator** defines the type of **comparison** between the **Condition Field** and the **Condition Value**.  
It tells the system **how to evaluate** whether the condition is true or false.  

---

![alt text](image-32.png)
![alt text](image-31.png)

## 2. Options
- `=` → Equals (e.g., `status = Active`).  
- `!=` → Not equals (e.g., `branch != Delhi`).  
- `>` → Greater than (e.g., `amount > 10000`).  
- `<` → Less than (e.g., `loanTenure < 12`).  
- `>=` → Greater than or equal to (e.g., `balance >= 500`).  
- `<=` → Less than or equal to (e.g., `discount <= 5`).  
- **Exists** → Checks if the field exists in the payload/data (useful for optional fields like `documentId`).  

---

## 3. Usage
- Use **= / !=** for **status or categorical checks**.  
  - Example: Disable Edit if `status = Finalized`.  

- Use **<, >, <=, >=** for **numeric/date comparisons**.  
  - Example: Trigger alert if `amount > 50000`.  

- Use **Exists** when you only need to verify **presence of a field**, not its value.  
  - Example: Ensure `documentId` exists before allowing update.  

---

## 4. System Behavior
- The operator defines the **rule evaluation logic**.  

- **If the operator is not selected:**  
  - The system appends conditions until an operator is chosen, treating them as part of the same block.  

- **Different operators can be combined** within the same **Group** for complex checks.  
  - Example: `(status = Active AND amount > 1000 AND branch != Mumbai)`.  

---

## 5. Best Practices
- Always **select the operator carefully** → missing/incorrect operators cause rule misfires.  
- Use **Exists** to guard against **optional/null fields**.  
- For **date comparisons**, ensure the format of `CreatedAt / UpdatedAt` matches the operator’s expectation (numeric timestamps vs. string dates).  
- Combine numeric operators with **alerts** to warn users when values go out of policy (e.g., `petty cash > allowed limit`).  
