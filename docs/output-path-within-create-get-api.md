# Feature: API URL (within Create Get API)

---

## 1. Description
The **API URL** is the endpoint that the system will call to **fetch data**.  
It tells the platform where the request should go when this Get API action is executed.  

---

![alt text](image-49.png)

## 2. How It Works
- The system sends a **GET request** to the API URL whenever the fetch action is triggered.  
- The response received is then processed using the **Output Path** and **Configure Output** fields.  
- Behavior depends on how the URL is structured:  
  - **Internal Service API** → relative path appended to system base URL.  
  - **External API** → complete URL provided directly.  

---

## 3. Usage Examples
- **Internal API** (base URL attached by system):  
  ```http
  API URL = /getEmployeeDetails
  Final Call = https://system.myapp.com/api/getEmployeeDetails
  ```
- **External API** (full path):

   ```http
    API URL = https://thirdparty.com/api/validateUser?id=123
    Final Call = https://thirdparty.com/api/validateUser?id=123
    ```

## 4. System Behavior

- This is a mandatory field → without it, the Get API cannot work.

- On execution, the system attempts to connect to the provided endpoint.

- If the API returns errors (e.g., 404 or 500), data will not map to output.

- Works together with:

- Output Path → tells which part of the response to extract.

- Configure Output → maps extracted keys to system fields.

## 5. Best Practices

- Always test the API URL in tools like Postman before configuring.

- For external APIs, always use HTTPS for security.

- Keep URLs versioned (e.g., /v1/getUser) to support upgrades.

- Document which environment the URL belongs to (Dev / Staging / Production).

- For dynamic URLs, use placeholders for parameters:
----
    https://thirdparty.com/api/user?id={{user_id}}
    