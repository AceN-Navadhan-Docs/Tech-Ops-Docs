# Feature: Hide Filter

---

## 1. Description
The **Hide Filter** setting controls whether the **search/filter bar** is visible to users in the view.  
It can be hidden selectively based on **platform** (web, mobile, or both).

---

![alt text](image-19.png)
![alt text](image-18.png)

## 2. Options
- **Web** → Hide filters only on the **web application**.  
- **Mobile** → Hide filters only on the **mobile app**.  
- **Both** → Hide filters on both platforms.  
- **(If not set)** → Filters are **visible by default**.  

---

## 3. Usage
- **Hide filters when:**  
  - The view already applies **fixed conditions** (e.g., *“Final Stage Data”* view where no user filtering is allowed).  
  - You want to **simplify UI** for field staff on mobile who should not perform complex searches.  

- **Keep filters when:**  
  - Users need flexibility to **search by ID, status, or date ranges**.  

---

## 4. System Behavior
- **If configured:**  
  - The **filter/search bar** will not appear in the UI for the selected platform(s).  

- **If not configured:**  
  - The system will show the **default filter components** (text box, dropdowns, etc.) for each column or field.  

- Behavior is **platform-specific**, so **web and mobile** can have different visibility rules.  

---

## 5. Best Practices
- **Hide filters** on **summary dashboards** to avoid clutter.  
- **Keep filters visible** for **operational or case management views** where users actively need to query data.  
- On **mobile**, prefer hiding filters if performance is an issue, or replace them with **simpler dropdowns**.  
