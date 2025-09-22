# Feature: Input Type (within Add API)

---

## 1. Description
The **Input Type** defines how data will be sent to the API when it’s triggered.  
It allows you to structure the API request payload as **Form Data, JSON, Query Parameters, or Row Data** depending on the API requirements.  

---

## 2. Options (from transcripts + UI)

### **Form Data**
- Sends key–value pairs (like HTML form submission).  
- Commonly used for simple APIs or when backend expects **form-encoded input**.  
- **Example:**
----
    amount = 5000
    branch = HQ001
    status = Approved


### **Raw JSON**
- Sends the payload as a structured **JSON object**.  
- Useful for modern APIs that consume **JSON bodies**.  
- **Example:**
```json
{
  "amount": 5000,
  "branch": "HQ001",
  "status": "Approved"
}

```
### Query Params

- Appends the data as URL parameters in a GET request.

- **Example:**
https://api.service.com/update?amount=5000&branch=HQ001&status=Approved

### Row Data

- Allows you to pass the entire row/record data dynamically into the API.

Uses placeholders like:

{{ user_id }} → replaced with actual user ID.

{{ fieldname }} → replaced with field values from the record.

Example template:

```json
{
  "user": "{{ user_id }}",
  "cashAmount": "{{ petty_cash }}",
  "branch": "{{ branch_code }}"
}
```

## 3. System Behavior

- When the API event fires:

    - The system checks the Input Type.

    - Based on it, builds the request payload accordingly.

    - For Row Data: placeholders are dynamically replaced with actual values from the record.

    - If a value is missing → system may use the Default Value (defined in Formdata mapping).

## 4. Usage Examples

- Form Data → Legacy APIs, internal system microservices.

- Raw JSON → Most modern REST APIs, third-party integrations.

- Query Params → APIs that work only on GET with parameters.

- Row Data → When you need to send the entire record (e.g., audit logging, data sync).

## 5. Best Practices

- Always confirm with the API documentation which input format is required.

- Use Row Data for dynamic, record-level integrations (keep mapping flexible).

- For external APIs, prefer JSON unless otherwise stated.

- When using Row Data, test payload templates with sample records to avoid missing values.