# 🔐 Salesforce Security – Complete Notes  

---

## 🔹 What is Salesforce Security?  
Salesforce security is used to control:
- Who can access data  
- What data they can see  
- What actions they can perform  

---

## 🔹 Security Layers in Salesforce  

### 1️⃣ Organization Level Security  
👉 Controls login access  

- Login Hours  
- Login IP Ranges  

📌 Example: User can login only between 9 AM – 6 PM  

---

### 2️⃣ Object Level Security  
👉 Controls access to objects  

Permissions:
- Create  
- Read  
- Edit  
- Delete  

📌 Controlled using:
- Profiles  
- Permission Sets  

📌 Example: User can read Account but cannot delete  

---

### 3️⃣ Field Level Security  
👉 Controls access to fields  

- Field visibility  
- Read-only fields  

📌 Example: Salary field hidden for some users  

---

### 4️⃣ Record Level Security  
👉 Controls access to records  

Controlled using:
- Organization-Wide Defaults (OWD)  
- Role Hierarchy  
- Sharing Rules  
- Manual Sharing  

📌 Example: User can see only their own records  

---

## 🔹 Role Hierarchy  
- Higher role users can access records of lower role users  

📌 Example: Manager can see Sales Executive records  

---

## 🔹 Profiles vs Permission Sets  

### Profile  
- Mandatory for every user  
- Defines base permissions  

### Permission Set  
- Additional permissions  
- Used to extend access  

---

## 🔹 Organization-Wide Defaults (OWD)  
👉 Default level of record access  

Types:
- Private  
- Public Read Only  
- Public Read/Write  

---

## 🔹 Sharing Rules  
👉 Used to extend record access  

- Based on roles or groups  

---

## 🔹 Manual Sharing  
👉 Record owner can manually share records  

---

## 🔹 Field Data Type Role in Security  
- Controls data format and basic validation  
- Example: Email must be valid format  

---

## 🔹 Validation vs Data Type  

- Data Type → Format validation  
- Validation Rule → Business logic validation  

---

## 🔹 Common Interview Scenarios  

### User cannot see record  
Check:
- Object permission  
- OWD  
- Role hierarchy  
- Sharing rules  

---

### User cannot see field  
👉 Field-Level Security issue  

---

### User cannot edit record  
👉 Could be:
- Read-only object  
- Field restriction  
- Record-level restriction  

---

### User cannot create record  
👉 Check:
- Create permission  
- Required fields  
- Validation rules  

---

## 🔹 Debugging Approach (Important)  

👉 Always check in order:

1. Object Level  
2. Field Level  
3. Record Level  

---

## 🔹 Key Concepts Summary  

- Security works in layers  
- Each layer restricts access further  
- All layers must allow access to see data  

---

## 🔥 One-Line Trick  

👉 Login → Object → Field → Record  

---

## 🎯 Interview Master Answer  

“Salesforce security is implemented in layers including organization level, object level, field level, and record level to control user access to data effectively.”


/**Salesforce security ensures data privacy by controlling who can access data, what they can see, and what actions they can perform.
It is implemented in four layers.
First is the organization level, which controls when and from where a user can log in using login hours and IP restrictions.
Second is object level security, which defines which objects a user can access and what operations they can perform, such as create, read, edit, and delete.
Third is field level security, which controls visibility of specific fields within an object.
Finally, record level security defines which records a user can access using mechanisms like OWD, role hierarchy, and sharing rules.”**/





# 🔐 Organization-Level Security in Salesforce  

---

## 🔹 Definition  
**Organization-Level Security** controls **when, from where, and how users can log in to Salesforce**.

- It is the **first layer of security**  
- If access is denied here ❌ → user cannot log in at all  

---

## 💡 Core Idea  
Before checking:
- Object access  
- Field access  
- Record access  

👉 Salesforce first checks:  
**“Can the user log in?”**

---

## 🔹 Components of Organization-Level Security  

### 1️⃣ Login Hours  

#### ✅ What is it?  
Defines the **time duration** in which a user is allowed to log in.

#### 💡 Example  
- Allowed: 9 AM – 6 PM  
- After 6 PM → ❌ Login not allowed  

#### 🎯 Interview Line  
“Login hours restrict users from accessing Salesforce outside defined business hours.”

---

### 2️⃣ Login IP Ranges  

#### ✅ What is it?  
Defines **from which IP addresses (network/location)** users can log in.

#### 💡 Example  
- Allowed: Office network  
- Home network → ❌ Access denied  

#### 🎯 Interview Line  
“Login IP ranges restrict users to log in only from trusted networks.”

---

### 3️⃣ Trusted IP Ranges  

#### ✅ What is it?  
Defines **safe IP ranges for the organization**

- No verification required from these IPs  

#### 💡 Example  
- Office IP marked as trusted → No OTP required  

---

### 4️⃣ Identity Verification  

#### ✅ What is it?  
Additional security check for login  

Includes:
- OTP (One-Time Password)  
- Email verification  
- Mobile verification  

#### 💡 Trigger Conditions  
- Login from new device  
- Login from unknown IP  

---

## 🔄 Login Flow  

When a user tries to log in:

1. Check **Login Hours**  
2. Check **IP Range**  
3. If unknown → ask for **Verification (OTP)**  
4. If failed ❌ → login blocked  

---

## 📌 Real-Life Example  

User: Sales Executive  

- Login at 10 AM from office → ✅ Allowed  
- Login at 11 PM → ❌ Blocked  
- Login from home network → ❌ Blocked or verification required  

---

## 🧠 Key Takeaways  

- First security layer (Entry Gate)  
- Controls login access  
- No login = No access to Salesforce  

---

## 🎯 Interview Answer  

“Organization-level security controls user login access using login hours and IP ranges, ensuring users can access Salesforce only at authorized times and from trusted locations.”