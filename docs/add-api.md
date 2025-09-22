# Behavior of Add API (Create Action API Mapping)

---

## 1. What Happens in the UI
Clicking **Add API** creates a **new API mapping block**.  

Each block contains:  
- **Action Name** → Label for this API action.  
- **Action Event** → When to trigger this API (e.g., *on Save, on Mass Update, on Rule Match*).  
- **URL Type** → Choose **With Base URL** (internal system) or **Without Base URL** (external API).  
- **API URL** → The actual endpoint (either appended to base URL or full external link).  
- **Input Type** → How data is sent (Form Data, Raw JSON, Query Params).  
- **Formdata Field / Value / Type / Default** → Mapping of fields to be sent.  
- A **minus (–) button** appears to remove this API block if no longer needed.  

---

![alt text](image-38.png)   
![alt text](image-37.png)
![alt text](image-39.png)

## 2. Core Concepts
From the calls:  

- You can **map multiple APIs** under a rule or event. Each one **fires based on configuration**.  
  - _Source: Call with Ankur and 1 other (1)_  

- **With Base URL** → API calls the system’s configured base path (**internal microservices**).  
- **Without Base URL** → API calls an **external service** (e.g., third-party, full external URL).  
  - _Source: Call with Ankur and 1 other (1)_  

- The **payload can be customized**:  
  - Send `payload.data`  
  - Send selected **API fields**  
  - Or send **static defaults**  

- Used for cases like:  
  - Auto-triggering an API when a **Save** happens (e.g., log updates).  
  - **Mass updates** sending a batch payload.  
  - Calling an **alert API** if a condition rule matches (e.g., petty cash > 10,000).  
  - _Source: Call with Ankur and 1 other_  

---

## 3. System Behavior After Add API
- Each **API block is independent**: you can configure different APIs for different actions.  
- When the chosen **Action Event** occurs, the system goes through all **mapped APIs** under that event and fires them in **sequence**.  

**Examples from transcripts:**  
- **On Save:** One API may update the internal DB, while another API notifies an external service.  
- **On Mass Update:** APIs may send **aggregated payloads** for multiple records.  

---

## 4. Best Practices
- Always **test APIs individually** before binding them here.  
- Use **With Base URL** for system-owned microservices → faster and more reliable.  
- Use **Without Base URL** carefully (external systems) → ensure **security (HTTPS, tokens)**.  
- Keep **Action Names descriptive** (e.g., `AuditAPI_Save`, `Notify_SMS`) to avoid confusion when multiple APIs are mapped.  
- Use **default values** to avoid breaking API calls when a field is missing.  
