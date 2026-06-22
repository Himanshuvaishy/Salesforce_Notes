# Create Surveys and Explore Survey Responses in Salesforce Lightning Experience

Salesforce Surveys allow organizations to **collect feedback from customers, employees, or partners** directly within Salesforce.

The survey responses are stored in Salesforce and can be analyzed to improve **customer satisfaction, product quality, and service performance**.

---

# 1. What is Salesforce Survey

A **Salesforce Survey** is a tool used to create questionnaires that collect feedback from users.

Surveys can be sent through:

- Email
- Survey link
- Salesforce Experience Cloud
- Embedded in websites

Responses are stored inside Salesforce for analysis.

---

# 2. Why We Use Salesforce Surveys

Surveys help organizations understand **customer experiences and satisfaction levels**.

### Benefits

- Collect customer feedback
- Measure satisfaction (CSAT, NPS)
- Improve services and products
- Track service quality
- Analyze customer opinions

---

# Example Scenario

After closing a **Support Case**, a company sends a survey asking:

```
How satisfied are you with our support service?
```

Customer selects:

- Very satisfied
- Satisfied
- Neutral
- Dissatisfied

Salesforce records the response for analysis.

---

# 3. Types of Survey Questions

Salesforce surveys support multiple question types.

| Question Type | Description |
|---------------|-------------|
| Multiple Choice | Select one option |
| Checkbox | Select multiple options |
| Rating | Rate service (1–5 stars) |
| Long Text | Write detailed feedback |
| Short Text | Short response |
| Net Promoter Score (NPS) | Customer loyalty score |

---

# 4. How Salesforce Surveys Work

```
Admin creates survey
        ↓
Survey link generated
        ↓
Survey sent to customers
        ↓
Customer submits response
        ↓
Responses stored in Salesforce
        ↓
Admin analyzes feedback
```

---

# 5. How to Enable Surveys

### Step 1

Go to:

```
Setup
```

---

### Step 2

Search:

```
Survey Settings
```

---

### Step 3

Enable:

```
Survey
```

Save.

---

# 6. How to Create a Survey

### Step 1

Open the **Surveys App**.

Go to:

```
App Launcher → Surveys
```

---

### Step 2

Click:

```
New Survey
```

Enter:

```
Survey Name
Description
```

Click **Create**.

---

### Step 3

Add Questions

Use the **Survey Builder** to add questions such as:

Example:

```
Q1: How satisfied are you with our service?
Q2: Would you recommend our company?
Q3: Additional comments
```

---

### Step 4

Activate Survey

Click:

```
Activate
```

Now the survey becomes available for responses.

---

# 7. How to Send a Survey

Surveys can be shared using:

### Survey Link

Salesforce generates a public URL.

Example:

```
https://survey.salesforce.com/abcd1234
```

---

### Email Invitation

Send survey through:

```
Email Templates
Flows
Process Builder
```

---

### Embedded Survey

Survey can be embedded in:

```
Websites
Customer portals
Experience Cloud
```

---

# 8. Explore Survey Responses

Once responses are submitted, they are stored in Salesforce.

Admins can view responses in the **Survey Responses object**.

---

## How to View Responses

Step 1

```
App Launcher → Surveys
```

Step 2

Select the survey.

Step 3

Open:

```
Survey Responses
```

You can view:

- Response details
- Individual answers
- Response time
- Respondent information

---

# 9. Analyze Survey Results

Salesforce allows analyzing survey results using:

- Reports
- Dashboards
- Charts

Example metrics:

```
Average rating
Customer satisfaction score
Net promoter score
Response trends
```

---

# 10. Example Use Cases

### Customer Satisfaction Survey

After a support case closes:

```
Case Closed → Send Survey → Collect Feedback
```

---

### Product Feedback Survey

Ask customers about:

```
Product quality
Feature requests
User experience
```

---

### Employee Feedback

Collect feedback about:

```
Work environment
Company policies
Management performance
```

---

# 11. Key Points

- Salesforce Surveys collect feedback directly in Salesforce.
- Surveys support multiple question types.
- Responses are stored in **Survey Response records**.
- Results can be analyzed using **reports and dashboards**.

---

# Interview Tip

Common Salesforce Interview Question:

**Q: What is Salesforce Survey?**

Answer:

Salesforce Survey is a tool that allows organizations to **create surveys, collect feedback from users, and analyze responses within Salesforce to improve customer experience and services.**



# Create Community and Community Users in Salesforce

Salesforce **Communities (Experience Cloud)** allow organizations to create portals where **external users such as customers, partners, or employees can access Salesforce data and collaborate**.

Examples of communities:

- Customer support portals
- Partner portals
- Employee collaboration portals

---

# 1. What is a Community in Salesforce

A **Community** is a branded online portal built on Salesforce that allows **external users to interact with Salesforce data and services**.

Communities are created using **Experience Cloud**.

External users can:

- View records
- Submit cases
- Collaborate with partners
- Access knowledge articles
- Track support requests

---

# 2. Why We Use Communities

Communities allow organizations to **extend Salesforce access to external users**.

### Benefits

- Self-service customer support
- Partner collaboration
- Reduced support workload
- Improved customer experience
- Secure external access

---

# Example Scenario

A company wants customers to:

```
- Submit support cases
- Track case status
- Read knowledge articles
```

Instead of contacting support every time, customers can use a **Customer Community Portal**.

---

# 3. Types of Salesforce Communities

Salesforce provides different community types.

| Community Type | Purpose |
|----------------|--------|
Customer Community | Customer self-service portals |
Partner Community | Collaboration with business partners |
Employee Community | Internal employee portals |

---

# 4. How Communities Work

```
Admin creates community
        ↓
Community site is generated
        ↓
External users are created
        ↓
Users log into community
        ↓
Users interact with Salesforce data
```

Communities run on **Experience Cloud Sites**.

---

# 5. Enable Communities (Experience Cloud)

### Step 1

Go to:

```
Setup
```

---

### Step 2

Search for:

```
Digital Experiences Settings
```

---

### Step 3

Enable:

```
Enable Digital Experiences
```

Salesforce will generate a **domain name**.

Example:

```
company.force.com
```

Save.

---

# 6. Create a Community

### Step 1

Go to:

```
Setup → All Sites
```

---

### Step 2

Click:

```
New
```

---

### Step 3

Choose a template.

Examples:

```
Customer Service Template
Partner Central Template
Build Your Own Template
```

---

### Step 4

Enter details:

```
Name
URL
Description
```

Example:

```
Customer Support Portal
```

Click **Create**.

---

### Step 5

Open **Experience Builder** to customize the community.

You can configure:

- Pages
- Branding
- Navigation
- Components

---

# 7. What is a Community User

A **Community User** is an **external user who can log in to a Salesforce community**.

These users usually belong to:

- Customers
- Partners
- Vendors

Community users are linked to a **Contact record**.

---

# 8. How to Create a Community User

Community users are created from **Contacts or Partner Contacts**.

---

## Step 1

Create an **Account and Contact**.

Example:

```
Account: ABC Company
Contact: John Smith
```

---

## Step 2

Open the **Contact Record**.

---

## Step 3

Click:

```
Enable Customer User
```

or

```
Enable Partner User
```

---

## Step 4

Enter user details:

```
Username
Email
Profile
Role
```

Example Profile:

```
Customer Community User
Partner Community User
```

Click **Save**.

---

# 9. Community User Login Process

```
Community User created
        ↓
Login credentials sent via email
        ↓
User accesses community URL
        ↓
User logs into community portal
```

Example login URL:

```
https://company.force.com/customerportal
```

---

# 10. Community vs Internal Users

| Feature | Internal User | Community User |
|-------|---------------|---------------|
Access | Full Salesforce access | Limited external access |
License | Salesforce license | Community license |
Purpose | Employees | Customers / Partners |

---

# 11. Key Points

- Communities are built using **Experience Cloud**.
- They allow **external users to access Salesforce data securely**.
- Community users are created from **Contact records**.
- Access is controlled through **profiles and permissions**.

---

# Interview Tip

Common Salesforce Interview Question:

**Q: How do you create a community user in Salesforce?**

Answer:

First create a **Contact under an Account**, then open the contact record and click **Enable Customer User or Enable Partner User**, assign a **profile and username**, and save the record.

# Show Parent Record Details on Child Record Through Related Record Component (Salesforce Lightning)

## 1. What is Related Record Component

The **Related Record Component** in Salesforce Lightning is used to **display fields from a related record directly on the current record page**.

It allows users to see **parent record information on the child record page** without navigating to the parent record.

This component is configured using **Lightning App Builder**.

---

# 2. Why We Use Related Record Component

The Related Record Component improves **user efficiency and visibility** by displaying important parent record data directly on the child record page.

### Benefits

- Quick access to parent record information
- Reduces navigation between records
- Improves productivity
- Provides better data visibility
- Enhances user experience

---

# Example Scenario

Object relationship:

```
Account (Parent)
   ↓
Contact (Child)
```

Requirement:

When users open a **Contact record**, they should also see **Account details** such as:

- Account Name
- Industry
- Phone
- Website

Using **Related Record Component**, these fields can be displayed directly on the Contact record page.

---

# 3. How Related Record Component Works

```
User opens Child Record
        ↓
Salesforce identifies parent relationship
        ↓
Related Record Component loads parent fields
        ↓
Parent record details displayed
```

Example:

```
Contact Record Page
      ↓
Related Record Component
      ↓
Account Details
```

---

# 4. Example Relationships

### Example 1 – Account and Contact

```
Account (Parent)
   ↓
Contact (Child)
```

Display **Account details on Contact record page**.

---

### Example 2 – Opportunity and Account

```
Account (Parent)
   ↓
Opportunity (Child)
```

Display **Account information on Opportunity record page**.

---

### Example 3 – Case and Account

```
Account (Parent)
   ↓
Case (Child)
```

Display **Account details on Case record page**.

---

# 5. How to Add Related Record Component (Step-by-Step)

### Step 1

Go to:

```
Setup → Lightning App Builder
```

---

### Step 2

Open the **Record Page** of the child object.

Example:

```
Contact Record Page
Opportunity Record Page
Case Record Page
```

Click:

```
Edit Page
```

---

### Step 3

From the component panel, drag the component:

```
Related Record
```

onto the record page.

---

### Step 4

Configure the component.

Select:

```
Related Record → Parent Object
```

Example:

```
Account
```

---

### Step 5

Choose **fields to display**.

Example fields:

```
Account Name
Industry
Phone
Website
```

---

### Step 6

Click:

```
Save → Activate
```

Now parent record details will appear on the child record page.

---

# 6. Related Record vs Related List

| Feature | Related Record | Related List |
|------|------|------|
Purpose | Displays parent record fields | Displays child records |
Example | Account fields on Contact page | Contacts list on Account page |
Data Display | Single related record | Multiple related records |

---

# 7. Key Points

- Related Record component shows **parent record details on a child record page**.
- Configured in **Lightning App Builder**.
- Helps reduce navigation between records.
- Improves **data visibility and productivity**.

---

# Interview Tip

Common Salesforce Interview Question:

**Q: How do you display parent record details on a child record page in Salesforce Lightning?**

Answer:

We use the **Related Record component in Lightning App Builder**, select the parent relationship, and display the required parent fields on the child record page.

# Different Ways to Make a Field Required in Salesforce

In Salesforce, a field can be made **required** in multiple ways depending on the **business requirement and level of control needed**.

The main methods are:

1. Field-Level Required
2. Page Layout Required
3. Validation Rule
4. Trigger

Each method works at a **different level of the system**.

---

# 1. Field-Level Required

## What is Field-Level Required

A field marked **Required at the field level** means the field **must always contain a value** whenever a record is created.

This rule applies across:

- All page layouts
- All profiles
- All record creation methods
- API integrations
- Data imports

---

## Why We Use Field-Level Required

Use this when the field **must always have a value under all circumstances**.

### Example

A company requires that **Account Name must always be entered**.

Since it is mandatory for all records, it is set as **Required at field level**.

---

## How to Make Field Required (Field Level)

Steps:

```
Setup → Object Manager
```

Select object:

```
Account / Contact / Opportunity
```

Then:

```
Fields & Relationships → Select Field
```

Click:

```
Edit
```

Check:

```
Required
```

Save.

---

## Advantages

- Enforced **everywhere in Salesforce**
- Works for **UI, API, integrations, and data imports**
- Simple to configure
- Ensures **strong data integrity**

---

## Disadvantages

- Cannot be bypassed for any user
- Not flexible for conditional requirements
- May break integrations if field is not provided
- Applies to all profiles and layouts

---

# 2. Page Layout Required

## What is Page Layout Required

A field can be marked **Required in a Page Layout**.

This means users **must fill the field when using that page layout**, but the rule **does not apply to API, integrations, or other layouts**.

---

## Why We Use Page Layout Required

This method is used when:

- Only certain users need the field
- Different page layouts exist
- Different business processes require different fields

---

## Example

Sales users must enter **Phone number** on Contact records, but integration systems may not provide it.

So the field is required **only in the Page Layout**.

---

## How to Make Field Required (Page Layout)

Steps:

```
Setup → Object Manager
```

Select object.

Example:

```
Contact
```

Then:

```
Page Layouts
```

Edit layout.

Click the field and check:

```
Required
```

Save.

---

## Advantages

- Easy to configure
- Flexible for different profiles and page layouts
- Does not affect integrations
- Good for **UI-level validation**

---

## Disadvantages

- Only works in **Salesforce UI**
- API and data imports can bypass it
- Not reliable for strict data validation

---

# 3. Validation Rule

## What is Validation Rule Required

A **Validation Rule** can enforce that a field must have a value **based on specific conditions**.

This method provides **advanced control**.

---

## Why We Use Validation Rules

Validation rules allow making a field required **only when certain conditions are met**.

Example conditions:

- Stage = Closed Won
- Country = USA
- Record Type = Enterprise

---

## Example

Opportunity Amount must be filled **only when Stage = Closed Won**.

Validation Rule:

```
AND(
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

Error Message:

```
Amount must be filled when opportunity is Closed Won.
```

---

## Advantages

- Supports **conditional logic**
- Works for **UI, API, and integrations**
- Highly flexible
- Can include complex business rules

---

## Disadvantages

- Requires formula knowledge
- Can become complex if many conditions exist
- Too many validation rules may affect maintainability

---

# 4. Trigger

## What is Required Field Using Trigger

A **Trigger** is Apex code that runs before or after database operations.

Triggers can enforce required fields using **custom logic written in Apex**.

---

## Why We Use Triggers

Triggers are used when:

- Complex logic is required
- Validation rules are not sufficient
- Advanced automation is needed

---

## Example

If **Account Industry = Banking**, then **Annual Revenue must be entered**.

Example Trigger:

```apex
trigger RequireRevenue on Account (before insert, before update) {
    for(Account acc : Trigger.new) {
        if(acc.Industry == 'Banking' && acc.AnnualRevenue == null){
            acc.addError('Annual Revenue is required for Banking accounts.');
        }
    }
}
```

---

## Advantages

- Supports **very complex logic**
- Fully customizable using Apex
- Can integrate with other business logic

---

## Disadvantages

- Requires **Apex programming knowledge**
- Harder to maintain
- Not recommended when validation rules can solve the requirement
- Increases code complexity

---

# Comparison of All Methods

| Method | Best For | Applies To | API Enforcement |
|------|------|------|------|
Field-Level Required | Always required | Entire org | Yes |
Page Layout Required | UI-only validation | Specific layout | No |
Validation Rule | Conditional requirements | Entire org | Yes |
Trigger | Complex logic | Entire org | Yes |

---

# Key Takeaway

Choose the method based on the requirement:

```
Always required → Field Level
UI required only → Page Layout
Conditional logic → Validation Rule
Complex logic → Trigger
```

---

# Interview Tip

Common Salesforce Interview Question:

**Q: What are the different ways to make a field required in Salesforce?**

Answer:

A field can be made required using:

1. Field-Level Required
2. Page Layout Required
3. Validation Rule
4. Apex Trigger

Each method has different **advantages and limitations depending on the business requirement**.

# Make a Field Read Only in Salesforce

In Salesforce, fields can be made **Read Only** using different methods depending on the **level of control required**.

Common ways to make a field read-only:

1. Field Level Security (FLS)
2. Page Layout
3. Validation Rule

Each method works at a **different layer of the system**.

---

# 1. Field Level Security (FLS)

## What is Field Level Security

**Field Level Security (FLS)** controls whether users can **view or edit a specific field** based on their **profile or permission set**.

If a field is set to **Read Only in FLS**, users can see the field but **cannot edit it**.

This restriction applies across:

- Salesforce UI
- API
- Integrations
- Data import tools

---

## Why We Use FLS

FLS is used when **certain users should not edit a field** due to security or compliance requirements.

Example:

Only **Finance team** can edit the **Annual Revenue field**, while other users can only view it.

---

## How to Make Field Read Only (FLS)

### Method

```
Setup → Object Manager
```

Select object.

Example:

```
Account
```

Then:

```
Fields & Relationships → Select Field
```

Click:

```
Set Field-Level Security
```

Check:

```
Read Only
```

for selected profiles.

Save.

---

## Advantages

- Strong security control
- Works across **UI, API, and integrations**
- Profile-based restrictions
- Ideal for sensitive data

---

## Disadvantages

- Not flexible for conditional logic
- Applies to entire profile
- Cannot change dynamically based on record conditions

---

# 2. Page Layout

## What is Page Layout Read Only

Fields can be marked **Read Only on a Page Layout**, which prevents users from editing the field **through the UI**.

However, the field can still be modified through:

- API
- Data import
- Integrations

---

## Why We Use Page Layout Read Only

Used when:

- Field should not be editable in UI
- But system integrations should still update it
- Different layouts require different behavior

Example:

**Account Rating** should not be edited by users but updated automatically by integration.

---

## How to Make Field Read Only (Page Layout)

Steps:

```
Setup → Object Manager
```

Select object.

Example:

```
Account
```

Then:

```
Page Layouts → Edit Layout
```

Click the field.

Check:

```
Read Only
```

Save.

---

## Advantages

- Simple to configure
- Layout-specific control
- Good for UI restrictions

---

## Disadvantages

- Only affects UI
- API and data imports can bypass it
- Not suitable for strong security control

---

# 3. Validation Rule

## What is Read Only Using Validation Rule

A **Validation Rule** can prevent users from updating a field by checking if the field value is changed.

This allows making a field read-only **based on conditions**.

---

## Why We Use Validation Rules

Validation rules allow:

- Conditional read-only behavior
- Business rule enforcement
- Complex logic

Example:

Once an **Opportunity Stage is Closed Won**, the **Amount field should not be changed**.

---

## Example Validation Rule

```
AND(
ISCHANGED(Amount),
ISPICKVAL(StageName,"Closed Won")
)
```

Error Message:

```
Amount cannot be modified after opportunity is Closed Won.
```

---

## How Validation Rule Works

```
User edits record
        ↓
Salesforce checks validation rule
        ↓
If condition = TRUE
        ↓
Record save is blocked
```

---

## Advantages

- Supports **conditional logic**
- Works for **UI, API, and integrations**
- Very flexible

---

## Disadvantages

- Requires formula knowledge
- Can become complex
- Harder to maintain if many rules exist

---

# Comparison of All Methods

| Method | Best Use Case | Applies To | API Enforcement |
|------|------|------|------|
Field Level Security | Security-based restrictions | Entire org | Yes |
Page Layout | UI restrictions | Specific layout | No |
Validation Rule | Conditional restrictions | Entire org | Yes |

---

# Key Takeaway

Choose the method based on requirement:

```
Security restriction → Field Level Security
UI restriction → Page Layout
Conditional restriction → Validation Rule
```

---

# Interview Tip

**Common Salesforce Interview Question**

Q: How can you make a field read-only in Salesforce?

Answer:

A field can be made read-only using:

1. Field Level Security
2. Page Layout
3. Validation Rule

Each method provides different levels of control depending on the business requirement.

# Data Import Wizard in Salesforce

## 1. What is Data Import Wizard

The **Data Import Wizard** is a Salesforce tool used to **import data into Salesforce objects from CSV files**.

It allows administrators and users to **insert new records or update existing records without using external tools**.

It is designed to be **simple, user-friendly, and suitable for small to medium data imports**.

---

# 2. Why We Use Data Import Wizard

Data Import Wizard is used when organizations need to **quickly upload data into Salesforce**.

### Common Use Cases

- Import new customer accounts
- Upload contacts from spreadsheets
- Add leads collected from events
- Update existing records
- Clean or migrate small datasets

---

# Example Scenario

A company collects **500 leads during a marketing event**.

The leads are stored in an Excel file.

Using **Data Import Wizard**, the admin uploads the CSV file and creates **Lead records in Salesforce**.

---

# 3. Supported Objects

Data Import Wizard supports both **Standard Objects and Custom Objects**.

### Standard Objects Supported

- Accounts
- Contacts
- Leads
- Campaign Members
- Person Accounts
- Solutions

### Custom Objects

All **custom objects** created in Salesforce can also be imported.

---

# 4. Data Import Wizard Limit

The wizard supports importing **up to 50,000 records at a time**.

For larger datasets, Salesforce recommends using **Data Loader**.

---

# 5. Data Import Wizard vs Data Loader

| Feature | Data Import Wizard | Data Loader |
|------|------|------|
Ease of Use | Easy (UI based) | Advanced tool |
Record Limit | 50,000 records | Millions of records |
Operations | Insert & Update | Insert, Update, Upsert, Delete |
Users | Admins & standard users | Mostly administrators |

---

# 6. How Data Import Wizard Works

```
Prepare CSV File
        ↓
Open Data Import Wizard
        ↓
Select Object
        ↓
Upload CSV File
        ↓
Map Fields
        ↓
Import Data
```

Salesforce then creates or updates records.

---

# 7. How to Access Data Import Wizard

### Step 1

Go to:

```
Setup
```

---

### Step 2

Search:

```
Data Import Wizard
```

---

### Step 3

Click:

```
Launch Wizard
```

---

# 8. Steps to Import Data

## Step 1 – Select Object

Choose the object where data will be imported.

Example:

```
Accounts
Contacts
Leads
Custom Object
```

---

## Step 2 – Choose Import Action

Options include:

- Add new records
- Update existing records
- Add and update records

---

## Step 3 – Upload CSV File

Upload the prepared **CSV file**.

Example CSV:

| First Name | Last Name | Email |
|-----------|-----------|-------|
| John | Smith | john@email.com |

---

## Step 4 – Map Fields

Map CSV columns to Salesforce fields.

Example:

```
CSV Column → Salesforce Field
First Name → First Name
Last Name → Last Name
Email → Email
```

---

## Step 5 – Start Import

Click:

```
Start Import
```

Salesforce processes the file and imports records.

---

# 9. Import Results

After the import finishes, Salesforce provides:

- Success report
- Error report

Admins can download these files to review import results.

---

# 10. Best Practices

Before importing data:

- Remove duplicate records
- Ensure required fields are included
- Use correct field formats
- Clean the CSV file
- Test with a small dataset first

---

# 11. Advantages

- Easy to use
- No external tool required
- Supports duplicate detection
- Allows field mapping
- Good for small data imports

---

# 12. Limitations

- Maximum **50,000 records**
- Limited object support
- Cannot delete records
- Not suitable for large data migration

---

# Key Points

- Data Import Wizard is used for **simple data import into Salesforce**.
- It works with **CSV files**.
- Supports **standard and custom objects**.
- Best suited for **small to medium datasets**.

---

# Interview Tip

**Common Salesforce Interview Question**

Q: What is the Data Import Wizard in Salesforce?

Answer:

The Data Import Wizard is a Salesforce tool used to **import data into standard or custom objects using CSV files**, supporting up to **50,000 records** with simple field mapping and duplicate detection.


# Data Loader in Salesforce

## 1. What is Data Loader

**Data Loader** is a Salesforce tool used to **import, export, update, and delete large volumes of data in Salesforce**.

It is mainly used by **Salesforce Administrators and Developers** for **data migration, data cleanup, and bulk data operations**.

Data Loader works with **CSV files** and allows operations on **millions of records**.

---

# 2. Why We Use Data Loader

Data Loader is used when organizations need to **manage large amounts of data efficiently**.

### Common Use Cases

- Bulk data import
- Data migration from other systems
- Mass updates to records
- Data backup
- Data cleanup
- Exporting Salesforce data

---

# 3. Data Loader Operations

Data Loader supports the following operations:

| Operation | Purpose |
|------|------|
Insert | Add new records |
Update | Modify existing records |
Upsert | Insert or update records |
Delete | Remove records |
Extract | Export records |
Extract All | Export all records including deleted ones |

---

# 4. Insert Operation

## What is Insert

The **Insert** operation is used to **add new records into Salesforce**.

---

## Example

CSV File:

| First Name | Last Name | Email |
|-----------|-----------|------|
John | Smith | john@email.com |

Using **Insert**, these records will be created as **new records** in Salesforce.

---

## Process

```
Prepare CSV file
        ↓
Open Data Loader
        ↓
Select Insert
        ↓
Choose Object
        ↓
Upload CSV file
        ↓
Map fields
        ↓
Execute
```

---

# 5. Update Operation

## What is Update

The **Update** operation modifies **existing records in Salesforce**.

This requires the **Record ID or External ID**.

---

## Example

CSV File:

| Id | Phone |
|----|------|
001A00000123XYZ | 9876543210 |

This updates the phone number of an existing account.

---

# 6. Upsert Operation

## What is Upsert

**Upsert = Update + Insert**

It updates existing records if they exist; otherwise it **creates new records**.

Upsert uses:

- Record ID
- External ID

---

## Example

CSV File:

| Email | First Name | Last Name |
|------|------|------|
john@email.com | John | Smith |

If the email already exists → record is **updated**  
If not → record is **inserted**.

---

# 7. Delete Operation

## What is Delete

The **Delete** operation removes records from Salesforce.

Records are moved to the **Recycle Bin**.

---

## Example

CSV File:

| Id |
|----|
001A00000123XYZ |

This record will be deleted.

---

# 8. Extract Operation

## What is Extract

The **Extract operation exports records from Salesforce**.

It allows admins to **download data into CSV files**.

---

## Example

Export all accounts.

Steps:

```
Select Extract
Choose Object → Account
Define SOQL query
Download CSV
```

Example Query:

```
SELECT Id, Name, Industry FROM Account
```

---

# 9. Extract All Operation

## What is Extract All

Extract All exports:

- Active records
- Deleted records
- Archived records

This is useful for **data recovery or auditing**.

---

## Example

Export all opportunities including deleted ones.

```
SELECT Id, Name, StageName FROM Opportunity
```

---

# 10. How Data Loader Works

```
Prepare CSV file
        ↓
Open Data Loader
        ↓
Choose Operation
        ↓
Select Object
        ↓
Map Fields
        ↓
Execute Operation
        ↓
Review Success/Error files
```

---

# 11. Data Loader Limits

| Feature | Limit |
|------|------|
Maximum records | Millions |
File format | CSV |
API used | Bulk API / SOAP API |

---

# 12. Data Loader vs Data Import Wizard

| Feature | Data Loader | Data Import Wizard |
|------|------|------|
Record Limit | Millions | 50,000 |
Operations | Insert, Update, Upsert, Delete, Export | Insert, Update |
Difficulty | Advanced | Easy |
Users | Admin / Developer | Admin / Standard user |

---

# 13. Advantages of Data Loader

- Supports **large data volumes**
- Supports **multiple operations**
- Allows **data export**
- Works with **all objects**
- Useful for **data migration**

---

# 14. Disadvantages of Data Loader

- Requires installation
- Requires technical knowledge
- Risk of mass data changes
- Requires CSV preparation

---

# Key Points

- Data Loader is used for **bulk data operations in Salesforce**.
- It supports **Insert, Update, Upsert, Delete, Extract, and Extract All**.
- Works with **CSV files**.
- Suitable for **large-scale data management**.

---

# Interview Tip

**Common Salesforce Interview Question**

Q: What is the difference between Insert, Update, and Upsert in Data Loader?

Answer:

- **Insert** → Adds new records  
- **Update** → Modifies existing records  
- **Upsert** → Updates existing records or inserts new records if they do not exist.
