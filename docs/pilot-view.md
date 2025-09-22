# Feature: Pilot View

---

## 1. Description
The **Pilot View** option determines whether a view is flagged as a **test/pilot configuration**.  
It’s mainly used when rolling out new **features or workflows** to a **limited group of users** before making them live for everyone.

---

![alt text](image-27.png)
![alt text](image-28.png)

## 2. Options
- **Yes** → Marks this view as a **Pilot View**. Only selected/test users will see and use it.  
- **No** → The view is a **normal production view**, visible to all eligible users based on their role/designation.  

---

## 3. Usage
- **Yes (Pilot enabled):**  
  - For **testing new configurations, APIs, or workflows** without impacting all users.  
  - **Example:** Trial run of a new *“Aggregated Petty Cash Report”* with a few supervisors.  

- **No (Pilot disabled):**  
  - For **standard, fully-rolled-out views** in production.  

---

## 4. System Behavior
- **If set to Yes:**  
  - The system restricts visibility to a **pilot group** (defined by admin/config).  
  - Regular users will **not see** the view in their dropdown.  

- **If set to No:**  
  - The view is available for **all users** matching role/designation/branch conditions.  

---

## 5. Best Practices
- Always **test new logic or API integrations** in a Pilot View before production rollout.  
- Use **Pilot Views** for **UAT (User Acceptance Testing)**.  
- Clearly **label Pilot Views** (e.g., `ReversalView_Pilot`) to avoid confusion with live ones.  
- Once stable, **disable Pilot** and migrate the config to the **production view**.  
