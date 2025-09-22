# Feature: Configure Output (within Create Get API)

---

## 1. Description
The **Configure Output** field is used to map the API response fields to your system’s **internal fields**.  
It ensures that the raw data fetched from the API is transformed into a format your system can understand and use.  

---

![alt text](image-50.png)

## 2. How It Works
- After the API response is fetched (**API URL + Output Path**), the system applies the mappings defined in **Configure Output**.  
- You define mappings in **{key:value}** pairs, where:  
  - **Key** = field from API response.  
  - **Value** = target field in your system.  

---

## 3. Usage Examples
### Example 1: Employee Data
API response:
```json
{
  "id": 123,
  "name": "Ankur",
  "dept": "Finance"
}
```

### Configure Output:

{id:user_id, name:user_name, dept:department}

----

### Result:

id → user_id

name → user_name

dept → department

### Example 2: Branch Master Data
```json
API response:

{ 
  "code": "BR001", 
  "desc": "Head Office" 
}

```

### Configure Output:

{code:branch_code, desc:branch_name}


### Result:

code → branch_code

desc → branch_name

## 4. System Behavior

- The system takes only the fields mentioned in Configure Output and maps them.

- Any fields not mapped are ignored.

- If an API field does not exist → system skips it (or uses defaults if defined elsewhere).

- These mapped fields can then be used in (Views, Rules, Other API payloads)

## 5. Best Practices

- Always match your internal naming convention (e.g., user_id, branch_code).

- Keep mappings simple — don’t over-map fields you don’t need.

- Test the output mapping by running the API and checking final values.

- Document mappings so other admins know which API fields map to which system fields.