# Feature: Select Branch

---

## 1. Description
The **Select Branch** setting restricts a view’s data to a specific **branch, route, or organizational unit**.  
It ensures that users only see data relevant to their **assigned branch/territory** instead of the entire dataset.

---

![alt text](image-22.png)

## 2. Options
- **Dropdown selection** of available branches/routes.  
- Can be configured as:  
  - **Single branch** → Fixed restriction.  
  - **Dynamic branch selection** → Based on the user’s role/designation.  
  - _Source: Call with Ankur and 1 other_  

---

## 3. Usage
Branch-based segregation is useful in:  
- **Banking/Finance** → Showing only transactions for a given branch.  
- **Field operations** → Restricting agents to their route’s customers.  
- **Collections** → Managers see only cases from their assigned region.  

✅ Ensures **data privacy** and prevents **cross-branch visibility**.  

---

## 4. System Behavior
- **If configured:**  
  - The system automatically **filters records by branch ID** before displaying the view.  

- **If not configured:**  
  - The view will show **data across all branches**.  

- When combined with **Designation ID:**  
  - Users will see only the **branch data mapped to their role**.  

---

## 5. Best Practices
- Always configure **Select Branch** for **multi-branch/multi-route systems** to prevent accidental data leakage.  
- For **supervisory roles**, allow broader branch access (e.g., cluster/division managers).  
- Keep **branch codes/names standardized** across views to maintain consistency.  
- Test views with **different branch-role combinations** to ensure correct segregation.  