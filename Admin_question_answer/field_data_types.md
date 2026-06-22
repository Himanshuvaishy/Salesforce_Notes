# 🔹 Field Data Types in Salesforce  

Field data types define what kind of data a field can store.

---

## 📝 Text-Based Data Types  

### • Text  
Stores short text values (up to 255 characters).  
**Example:** Name = Himanshu  

### • Text Area  
Stores longer text (multi-line input).  
**Example:** Address = "Delhi, India, 110001"  

### • Long Text Area  
Stores very large text (up to 131,072 characters).  
**Example:** Description of a case or feedback  

### • Rich Text Area  
Stores formatted text (bold, images, links).  
**Example:** Product description with images and styling  

### • Encrypted Text  
Stores sensitive data in encrypted form.  
**Example:** Password, Aadhaar Number  

---

## 🔢 Number-Based Data Types  

### • Number  
Stores numeric values.  
**Example:** Age = 25  

### • Currency  
Stores monetary values with currency symbol.  
**Example:** Salary = ₹50,000  

### • Percent  
Stores percentage values.  
**Example:** Discount = 10%  

---

## 📅 Date & Time Data Types  

### • Date  
Stores only date.  
**Example:** DOB = 01/01/2000  

### • Date/Time  
Stores both date and time.  
**Example:** Login Time = 05/04/2026 10:30 AM  

### • Time  
Stores only time.  
**Example:** Meeting Time = 02:00 PM  

---

## 📧 Specialized Data Types  

### • Email  
Stores email format and validates it.  
**Example:** test@gmail.com  

### • Phone  
Stores phone numbers.  
**Example:** +91 9876543210  

### • URL  
Stores website links.  
**Example:** https://www.google.com  

---

## 🔘 Boolean & Selection Data Types  

### • Checkbox (True/False)  
Stores boolean values.  
**Example:** Is Active = True  

### • Picklist  
Provides predefined options (single select).  
**Example:** Status = Active / Inactive  

### • Multi-Select Picklist  
Allows selecting multiple values.  
**Example:** Skills = Java, Python, Apex  

---

## 🔗 Relationship Data Types  

### • Lookup Relationship  
Creates a loose relationship between two objects.  
**Example:** Contact linked to Account  

### • Master-Detail Relationship  
Creates a strong relationship (child depends on parent).  
**Example:** Order (child) depends on Customer (parent)  

### • External Lookup Relationship  
Links Salesforce object to external data source.  
**Example:** Linking Salesforce record to external system data  

### • Indirect Lookup Relationship  
Links external object to standard/custom object.  
**Example:** External Order linked to Account via external ID  

---

## ⚙️ Advanced / System Data Types  

### • Auto Number  
Automatically generates unique numbers.  
**Example:** Order Number = ORD-0001  

### • Formula  
Calculates value based on other fields.  
**Example:** Total = Price × Quantity  

### • Roll-Up Summary  
Calculates values from child records (only in master-detail).  
**Example:** Total Amount of all Orders under an Account  

---

## 📌 Other Useful Data Types  

### • Geolocation  
Stores latitude and longitude.  
**Example:** Location = 28.6139° N, 77.2090° E  

### • Address  
Stores complete address fields together.  
**Example:** Street, City, State, ZIP Code  

---

## 🎯 Interview-Friendly Line  
“A field data type in Salesforce defines the type of data a field can store, such as text, number, date, or relationships.”

“A field data type in Salesforce defines the type of data a field can store, along with how that data is displayed to users and validated to ensure accuracy. For example, a Text field is used for short strings, while a Number field is used for numeric values. Choosing the right data type is crucial for data integrity and user experience.”

# 🔹 Salesforce Field Data Types – Real-Life Scenarios  

---

## 📝 Text-Based Scenarios  

### Scenario 1: Store Customer Name  
👉 Use: **Text**  
**Reason:** Short string, no formatting needed  

### Scenario 2: Store Address or Comments  
👉 Use: **Text Area**  
**Reason:** Multi-line input required  

### Scenario 3: Store Detailed Feedback / Case Description  
👉 Use: **Long Text Area**  
**Reason:** Large amount of text  

### Scenario 4: Product Description with Formatting  
👉 Use: **Rich Text Area**  
**Reason:** Needs bold, images, links  

### Scenario 5: Store Sensitive Data (e.g., PAN/Aadhaar)  
👉 Use: **Encrypted Text**  
**Reason:** Data security  

---

## 🔢 Number-Based Scenarios  

### Scenario 6: Store Age or Quantity  
👉 Use: **Number**  
**Reason:** Plain numeric value  

### Scenario 7: Store Salary or Deal Amount  
👉 Use: **Currency**  
**Reason:** Monetary value with currency  

### Scenario 8: Store Discount or Success Rate  
👉 Use: **Percent**  
**Reason:** Percentage format  

---

## 📅 Date & Time Scenarios  

### Scenario 9: Store Date of Birth  
👉 Use: **Date**  
**Reason:** Only date needed  

### Scenario 10: Track Login or Activity Time  
👉 Use: **Date/Time**  
**Reason:** Both date and time required  

### Scenario 11: Store Meeting Time Only  
👉 Use: **Time**  
**Reason:** Only time needed  

---

## 📧 Specialized Scenarios  

### Scenario 12: Store Email ID  
👉 Use: **Email**  
**Reason:** Built-in validation  

### Scenario 13: Store Contact Number  
👉 Use: **Phone**  
**Reason:** Phone format support  

### Scenario 14: Store Website Link  
👉 Use: **URL**  
**Reason:** Clickable link  

---

## 🔘 Boolean & Selection Scenarios  

### Scenario 15: Active/Inactive Status  
👉 Use: **Checkbox**  
**Reason:** True/False value  

### Scenario 16: Customer Type (Gold/Silver/Platinum)  
👉 Use: **Picklist**  
**Reason:** Fixed options  

### Scenario 17: Skills Selection (Multiple Options)  
👉 Use: **Multi-Select Picklist**  
**Reason:** Multiple selections allowed  

---

## 🔗 Relationship Scenarios  

### Scenario 18: Link Contact to Account  
👉 Use: **Lookup Relationship**  
**Reason:** Loose relationship  

### Scenario 19: Order must belong to Customer  
👉 Use: **Master-Detail Relationship**  
**Reason:** Strong dependency  

### Scenario 20: Connect External System Data  
👉 Use: **External Lookup**  
**Reason:** External data integration  

### Scenario 21: External Order linked to Account  
👉 Use: **Indirect Lookup**  
**Reason:** External + internal linking  

---

## ⚙️ Advanced Scenarios  

### Scenario 22: Auto-generate Invoice Number  
👉 Use: **Auto Number**  
**Reason:** Unique auto-generated value  

### Scenario 23: Calculate Total Price  
👉 Use: **Formula**  
**Reason:** Derived value (Price × Quantity)  

### Scenario 24: Sum of All Child Records  
👉 Use: **Roll-Up Summary**  
**Reason:** Aggregate calculation  

---

## 📌 Other Scenarios  

### Scenario 25: Track Customer Location  
👉 Use: **Geolocation**  
**Reason:** Latitude & Longitude  

### Scenario 26: Store Full Address  
👉 Use: **Address**  
**Reason:** Structured address fields  

---

## 🎯 Interview Tip  
Always choose a field type based on:
- Nature of data (text, number, relation)  
- Validation needs  
- Business requirement  


# 🔹 Field Data Types – Interview Style Answers  

---

## 📝 Text-Based  

### Text  
👉 “I will use Text field because it stores short string values like names without any formatting requirement.”  

### Text Area  
👉 “I will use Text Area because it allows multi-line input for storing data like address or comments.”  

### Long Text Area  
👉 “I will use Long Text Area because it can store a large amount of text such as descriptions or feedback.”  

### Rich Text Area  
👉 “I will use Rich Text Area because it supports formatting like bold text, images, and links.”  

### Encrypted Text  
👉 “I will use Encrypted Text because it secures sensitive information like Aadhaar or passwords.”  

---

## 🔢 Number-Based  

### Number  
👉 “I will use Number field because it stores numeric values without any formatting like age or quantity.”  

### Currency  
👉 “I will use Currency field because it stores monetary values with proper currency format.”  

### Percent  
👉 “I will use Percent field because it stores values in percentage format like discount or success rate.”  

---

## 📅 Date & Time  

### Date  
👉 “I will use Date field because it stores only date values like date of birth.”  

### Date/Time  
👉 “I will use Date/Time field because it stores both date and time like login timestamp.”  

### Time  
👉 “I will use Time field because it stores only time values like meeting time.”  

---

## 📧 Specialized  

### Email  
👉 “I will use Email field because it validates proper email format automatically.”  

### Phone  
👉 “I will use Phone field because it is designed to store phone numbers.”  

### URL  
👉 “I will use URL field because it stores clickable web links.”  

---

## 🔘 Boolean & Selection  

### Checkbox  
👉 “I will use Checkbox because it stores true or false values like active or inactive status.”  

### Picklist  
👉 “I will use Picklist because it restricts users to predefined values, ensuring data consistency.”  

### Multi-Select Picklist  
👉 “I will use Multi-Select Picklist because it allows users to select multiple values from predefined options.”  

---

## 🔗 Relationship  

### Lookup Relationship  
👉 “I will use Lookup Relationship because it creates a loose connection between two objects.”  

### Master-Detail Relationship  
👉 “I will use Master-Detail Relationship because it creates a strong dependency where child records depend on parent.”  

### External Lookup  
👉 “I will use External Lookup because it connects Salesforce data with external systems.”  

### Indirect Lookup  
👉 “I will use Indirect Lookup because it links external objects with standard or custom objects using external IDs.”  

---

## ⚙️ Advanced  

### Auto Number  
👉 “I will use Auto Number because it automatically generates unique values like order numbers.”  

### Formula  
👉 “I will use Formula field because it calculates values dynamically based on other fields.”  

### Roll-Up Summary  
👉 “I will use Roll-Up Summary because it performs aggregate calculations on child records.”  

---

## 📌 Other  

### Geolocation  
👉 “I will use Geolocation because it stores latitude and longitude for location tracking.”  

### Address  
👉 “I will use Address field because it stores structured address details like street, city, and postal code.”  

---