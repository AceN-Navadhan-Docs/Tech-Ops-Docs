# Feature: API URL (within Add API)

---

## 1. Description
The **API URL** is the actual **endpoint address** that the system will call when the configured **Action Event** is triggered.  
Its behavior depends on the **URL Type** you selected:  

- **With Base URL** → API URL is appended to the system’s base path.  
- **Without Base URL** → Full external API link must be provided.  

---

![alt text](image-43.png)

## 2. How It Works
- **If With Base URL:**  
  - You only enter the **relative path**.  
  - Example: `/updateStatus`  
  - System constructs:  
    ```text
    https://system.myapp.com/api/updateStatus
    ```  

- **If Without Base URL:**  
  - You must provide the **full endpoint**.  
  - Example:  
    ```text
    https://sms-provider.com/sendMessage
    ```  

---

## 3. System Behavior
- This field is **mandatory** → without it, the API mapping cannot function.  
- The system **validates the format**:  
  - **Relative path** for *With Base URL*.  
  - **Full HTTPS/HTTP URL** for *Without Base URL*.  
- When the **event fires**, the request is made directly to this API URL, using the configured **Input Type** and **payload**.  

---

## 4. Usage Examples
- **Internal API (with base URL):**  
  - API URL = `/saveTransaction`  
  - Trigger = *On Save*  
  - Purpose = Send transaction data to internal accounting service.  

- **External API (without base URL):**  
  - API URL = `https://notify-service.com/alert`  
  - Trigger = *On Rule Match*  
  - Purpose = Send SMS/email alert when petty cash > 10,000.  

---

## 5. Best Practices
- Always check if the **API URL** is **relative or full**, based on **URL Type**.  
- For **external URLs**, ensure **HTTPS** and proper **authentication headers**.  
- Test the API URL separately in tools (like **Postman**) before mapping.  
- Keep API URL paths **versioned** (e.g., `/v1/updateStatus`) for **future-proofing**.  
