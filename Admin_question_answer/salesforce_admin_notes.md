# 📘 Salesforce Revision Notes

---

## 🧠 CRM (Customer Relationship Management)

CRM is a concept or system used to manage customer data, track sales activities, and improve customer relationships.


CRM is a concept used to manage customer data, track sales activities, and improve customer relationships. Salesforce is a cloud-based platform that provides tools to implement this concept. It uses objects for data management, Flow Builder for automation, reports and dashboards for analysis, and security features like profiles and roles to control access.      


## 🧠 Salesforce

Salesforce is a cloud-based CRM platform that provides tools to manage customer data, automate processes, and improve customer relationships in a centralized system.

Salesforce is a cloud based  CRM platform  that helps to companiese manage customer data,track sales activites,and improve customer relationship.It also provide tools to help companiese to automate thier bussiness process and improve customer relationship in a centralized system.

---

## 🧠 CRM vs Salesforce

CRM is a concept that defines how to manage customer relationships, whereas Salesforce is a platform that provides tools to implement that concept.

---

## 🧠 Data Model

“A data model in Salesforce defines how data is structured, stored, and connected using objects, fields, and relationship.

A data model in Salesforce defines how data is structured and organized using objects, fields, and relationships.

---

## 🧠 Object

An object in Salesforce basically is a database table that stores data in the form of records and Object can be standard (predefined by Salesforce) or custom (created by users to meet specific business needs).

---

## 🧠 Field

A field is an attribute of an object that stores specific information about a record.

---
## Field Data Types

A field data type defines the type of value a field can hold (such as text, number, date, or relationships) and determines how the data is stored and used in Salesforce.

# 🔹 Types of Fields in Salesforce  

## ✅ 1. Standard Fields  
- Predefined by Salesforce  
- Available by default in standard objects  
- Cannot be deleted (only limited customization)  

**📌 Examples:**  
- Name  
- Created Date  
- Owner  
- Last Modified Date  

---

## ✅ 2. Custom Fields  
- Created by users according to business needs  
- Fully customizable  
- Can be deleted or modified  

**📌 Examples:**  
- Customer Type  
- Order Number  
- Loyalty Points  

---

# 🔹 Standard vs Custom Fields (Comparison)

| Feature     | Standard Fields        | Custom Fields            |
|------------|----------------------|--------------------------|
| Creation    | By Salesforce        | By User/Admin            |
| Flexibility | Limited              | Highly flexible          |
| Deletion    | Cannot delete        | Can delete               |
| Naming      | Fixed                | Ends with __c            |
| Example     | Name, CreatedDate    | Email__c, Age__c         |

---

## 💡 Important Note  
- Custom fields always have `__c` at the end (e.g., `Phone_Number__c`)  
- Standard fields do not have `__c`  

---

## 🎯 Interview-Friendly Answer  
“Salesforce fields are of two types: standard fields, which are predefined by Salesforce, and custom fields, which are created by users to meet specific business requirements.”

## 🧠 Record


“A record is an individual or single  data entry in an object that stores information or data  using fields.”

---

## 🧠 Relationship

A relationship in Salesforce defines how two objects are connected to each other.

---

## 🧠 Lookup Relationship

A lookup relationship is a loosely connected relationship where the child record can exist without a parent.

---

## 🧠 Master-Detail Relationship

A master-detail relationship is a strongly connected relationship where the child record depends on the parent, and deleting the parent also deletes the child.

---

## 🧠 Standard Object

Standard objects are predefined objects provided by Salesforce, such as Account, Contact, and Opportunity.

---

## 🧠 Custom Object

Custom objects are objects created by users to meet specific business requirements.

---

## 🧠 User

A user is an individual who logs into Salesforce, typically an employee of the organization.

---

## 🧠 Profile

A profile defines what actions a user can perform on objects, such as create, read, update, and delete.

---

## 🧠 Permission Set

A permission set provides additional permissions to users beyond what is defined in their profile.

---

## 🧠 Role

A role controls record-level access by defining which records a user can see based on hierarchy.

---

## 🧠 Sharing

Sharing rules are used to extend record access to users beyond their role hierarchy.

---

## 🧠 Flow (Automation)

Flow is an automation tool in Salesforce used to automate business processes such as creating, updating, or sending data automatically.

---

## 🧠 Reports

Reports are used to display and analyze data stored in Salesforce.

---

## 🧠 Dashboards

Dashboards are visual representations of reports that provide insights through charts and graphs.

---

# 🔥 Final Memory Trick

- CRM = Concept  
- Salesforce = Platform  
- Objects = Data  
- Flow = Automation  
- Security = Access  

---

### ✅ Definition  
A **Formula Field** is a read-only field that automatically calculates its value based on other fields using a formula.

---

### 💡 Key Points  
- No manual input required  
- Value is calculated in real-time  
- Always up to date  
- Read-only (user cannot edit)  

---

### 📌 Example  
Fields:  
- Price = 1000  
- Quantity = 2  

Formula:

Total = Price * Quantity


Output:  
- Total = 2000  

---

### 📊 Common Use Cases  
- Calculate total amount  
- Calculate age from DOB  
- Conditional logic (IF statements)  

---

### 🎯 Interview Answer  
“I will use a Formula field when I need to calculate values dynamically based on other fields without storing data manually.”

---

## 🔹 Roll-Up Summary Field  

### ✅ Definition  
A **Roll-Up Summary Field** calculates values from related child records and displays the result on the parent record.

---

### 💡 Key Points  
- Works only with **Master-Detail Relationship**  
- Calculation is done on child records  
- Result is stored on parent  
- Supports aggregate functions  

---

### 📌 Types of Calculations  
- **SUM** → Total of values  
- **COUNT** → Number of child records  
- **MIN** → Minimum value  
- **MAX** → Maximum value  

---

### 📌 Example  
Parent Object: Account  
Child Object: Orders  

Orders Data:  
- Order1 Amount = 1000  
- Order2 Amount = 2000  

Roll-Up Summary:

Total Order Amount = SUM(Order Amount)


Output:  
- Total = 3000  

---

### 📊 Common Use Cases  
- Total sales per account  
- Count of contacts under account  
- Maximum deal value  

---

### 🎯 Interview Answer  
“I will use a Roll-Up Summary field to calculate aggregated values like sum or count from child records in a master-detail relationship.”

---

## 🔥 Formula vs Roll-Up Summary  

| Feature | Formula Field | Roll-Up Summary |
|--------|-------------|----------------|
| Data Source | Same record | Child records |
| Storage | Not stored (calculated) | Stored |
| Relationship Needed | No | Yes (Master-Detail) |
| Use Case | Field calculations | Aggregations |

---

## 🚀 Quick Trick to Remember  
- **Formula → Own record calculation**  
- **Roll-Up → Child to Parent calculation**

---

## 😏 Tricky Interview Questions  

### ❓ Q1: When should you NOT use a Roll-Up Summary field?  

👉 Answer:  
- When objects are in **Lookup Relationship (not Master-Detail)**  
- When you need real-time calculation across unrelated objects  
- When complex logic is required beyond SUM, COUNT, MIN, MAX  
- When you need aggregation across multiple levels (grandchild data)  

---

### ❓ Q2: What will you use instead of Roll-Up Summary in Lookup Relationship?  

👉 Answer:  
“I will use tools like Flow, Apex Trigger, or Declarative Lookup Rollup Summaries (DLRS) to achieve similar functionality.”

---

### ❓ Q3: Difference between Formula and Roll-Up in one line?  

👉 Answer:  
“Formula calculates values within the same record, whereas Roll-Up Summary aggregates values from child records.”

---

### ❓ Q4: Can we edit Formula or Roll-Up field values manually?  

👉 Answer:  
“No, both are system-generated fields and cannot be edited manually.”

---

### ❓ Q5: Can Roll-Up Summary work on standard Lookup?  

👉 Answer:  
“No, it only works with Master-Detail Relationship.”

---

## 🎯 Final Interview Tip  
Always explain:
👉 What it is + When to use + Limitation + Alternative  

