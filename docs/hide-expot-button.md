
## 1. Description
The **Hide Export Button** option controls whether the **Export functionality** (typically CSV/Excel download) is visible to users in the view.  
It can be hidden **platform-wise** (web, mobile, or both).

---

![alt text](image-20.png)
![alt text](image-21.png)

## 2. Options
- **Web** → Hide the export button only in the **web version**.  
- **Mobile** → Hide the export button only in the **mobile app**.  
- **Both** → Hide the export button in both platforms.  
- **(If not set)** → Export option is **available by default**.  

---

## 3. Usage
- **Hide export when:**  
  - Data is **sensitive** (e.g., customer KYC details, confidential financials).  
  - Exporting could lead to **compliance/security issues**.  
  - The dataset is **very large** and exporting would cause **performance strain**.  

- **Allow export when:**  
  - Users (e.g., **managers, back-office staff**) need offline analysis.  
  - Reports must be **shared outside** the system.  

---

## 4. System Behavior
- **If enabled (hidden):**  
  - Export button will be hidden for selected platform(s).  
  - Users won’t be able to download the dataset directly.  

- **If disabled (visible):**  
  - Export button will appear in the **view toolbar**.  
  - Clicking it will generate an export file with the **currently visible dataset** (subject to filters/conditions).  

---

## 5. Best Practices
- Hide export for **field/mobile users** who only need to act on-screen, not download.  
- Allow export for **supervisors or analysts** who work with data offline.  
- Always align export visibility with **data governance policies**.  
- For **large datasets**, combine export with **Max Record per Request** or schedule exports via **backend jobs** instead of live downloads.  
