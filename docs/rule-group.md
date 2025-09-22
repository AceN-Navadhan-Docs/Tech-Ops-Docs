# Feature: +Rule and +Group (Rule Engine Controls)

---

## 1. Description
These **buttons are the building blocks** of the rule engine.  

- **+Rule** → Adds a single condition row where you can define a field, operator, and value.  
- **+Group** → Creates a container (group) where multiple rules can be **nested together** under a logical block.  

---

![alt text](image-30.png)

## 2. Options & Behavior
### +Rule
- Creates a **new condition row**.  
- Each row includes fields like:  
  - **Condition Field**  
  - **Operator**  
  - **Condition Value**  
  - **Check Data With**  
- Multiple rules can be added **one below another**.  
- Default logical connector between rules is **AND** (though groups can change this to more complex logic).  

### +Group
- Creates a **sub-group** inside which you can add further **+Rule** or even another **+Group**.  
- Helps create **nested logic**, for example:  

        Group 1: (status = Finalized AND amount > 1000)  
        Group 2: (branch = Delhi OR branch = Mumbai) 
    Groups can be given colors and labels for easier identification.

## 3. Usage

Use +Rule when you need a simple condition.

Example: amount > 5000.

Use +Group when you need nested or complex conditions involving multiple rules.

Example: (status = Pending AND branch = Lucknow).

---

## 4. System Behavior

The engine evaluates rules inside a group first, then applies group-level logic.

Groups can be nested multiple levels:

Example: Group 1 → Group 1.1 → Rule 1.1.1.

If a group evaluates to true, its action (e.g., disable edit, show alert, color highlight) is triggered.

---

## 5. Best Practices

Use +Group for clarity instead of piling too many AND/OR rules flat.

Always label/color-code groups to make them readable as rules grow.

Start with +Rule for simple checks; expand into +Group only if necessary.

Keep groups modular → avoid very deep nesting, as debugging becomes difficult. 
