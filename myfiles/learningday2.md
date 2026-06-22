# Salesforce Learning Notes

## Day 1 – Salesforce Fundamentals

### 1. What is Salesforce

**Salesforce** is a **cloud-based Customer Relationship Management (CRM) platform** used by companies to manage customer data, sales processes, marketing campaigns, and customer support operations.

Instead of installing software on local machines, Salesforce runs on the **cloud**, which means users can access it from anywhere through a web browser.

#### What Businesses Use Salesforce For

- Managing **customers**
- Tracking **sales opportunities**
- Running **marketing campaigns**
- Handling **customer support cases**
- Automating **business processes**

#### Key Features

- **Cloud Platform**  
  No local installation required; everything runs on the internet.

- **Multi-Tenant Architecture**  
  Many companies share the same infrastructure while their data remains secure and isolated.

- **Highly Customizable**  
  Businesses can create custom objects, fields, and automation.

- **Large Ecosystem**  
  Thousands of apps available on **AppExchange**.

- **Strong Security Model**  
  Role-based access, profiles, permission sets, and sharing rules.

---

### 2. Salesforce Architecture

Salesforce stores data in a structured hierarchy similar to a database.

```
App
 ↓
Object
 ↓
Record
 ↓
Field
```

#### Definitions

**App**  
A collection of objects, tabs, and tools used for a specific business function.

**Object**  
Similar to a **database table** that stores a specific type of data.

**Record**  
A **row in the object table** representing a single entry.

**Field**  
A **column in the object table** used to store a specific data value.

#### Example

Object: **Account**

Fields:
- Name
- Industry
- Phone

Record Example:

| Name | Industry |
|-----|------|
| ABC Pvt Ltd | Manufacturing |

---

### 3. Standard vs Custom Objects

Objects are the core containers that store data in Salesforce.

#### Standard Objects

These objects are **created by Salesforce by default** and come preconfigured for common CRM functionality.

Examples:

- **Account** → Company or organization
- **Contact** → Person related to an account
- **Lead** → Potential customer
- **Opportunity** → Sales deal
- **Case** → Customer support issue

---

#### Custom Objects

Custom objects are **created by administrators or developers** when business needs are not covered by standard objects.

Examples:

- Student
- Course
- Invoice
- Project

Custom objects allow organizations to store **custom business data**.

---

# Day 2 – Fields & Data Management

Fields store specific pieces of information in records.

### Common Field Types

Salesforce provides multiple field types depending on the kind of data you want to store.

| Field Type | Description |
|------|------|
| Text | Stores short text values |
| Text Area | Stores longer text |
| Long Text Area | Stores large text blocks |
| Rich Text Area | Supports formatted text |
| Number | Numeric values |
| Currency | Monetary values |
| Date | Calendar date |
| Checkbox | True / False value |
| Picklist | Predefined list of options |
| Multi-Select Picklist | Multiple options selectable |
| Email | Email address |
| Phone | Phone number |
| URL | Website link |

---

### Global Picklist Value Sets

A **Global Picklist Value Set** allows multiple objects to **reuse the same picklist values**.

Example:

Industry values used in:

- Account
- Lead
- Opportunity

Benefits:

- Consistency
- Easier maintenance
- Centralized management

---

### Dependent Picklists

Dependent picklists display values **based on another field's value**.

Example:

```
Country → State
```

If Country = **India**

Available states may be:

- Delhi
- Maharashtra
- Karnataka

#### Controlling Field Types

A controlling field can be:

- Picklist
- Checkbox

---

### Formula Fields

A **Formula Field** automatically calculates a value using logic or mathematical expressions.

Example:

```
Total Price = Quantity * Price
```

Salesforce automatically calculates the result when the record is viewed.

#### Common Formula Functions

- `IF()` → Conditional logic
- `AND()` → Multiple conditions must be true
- `OR()` → At least one condition must be true
- `TEXT()` → Converts value to text
- `CASE()` → Multiple condition mapping
- `ISPICKVAL()` → Checks picklist value

---

# Day 3 – Relationships

Relationships connect objects together.

### Lookup Relationship

A **Lookup Relationship** creates a **loose connection between two objects**.

#### Features

- Parent record **optional**
- Child record **can exist independently**
- No roll-up summary support

Example:

```
Contact → Account
```

A contact may belong to an account, but it is **not mandatory**.

---

### Master-Detail Relationship

A **Master-Detail Relationship** creates a **strong dependency between objects**.

#### Features

- Parent record **required**
- Child record **cannot exist without parent**
- Supports **Roll-Up Summary Fields**
- Inherits **security and ownership from parent**

Example:

```
Order → Order Item
```

If the order is deleted, the order items are automatically deleted.

---

### Roll-Up Summary Fields

Roll-up summary fields are available **only in Master-Detail relationships**.

They allow calculations based on child records.

Functions available:

- `COUNT`
- `SUM`
- `MIN`
- `MAX`

Example:

```
Account
 ↑
Total Opportunity Amount
 ↑
Opportunity records
```

Salesforce automatically sums the values from related opportunities.

---

### Lookup Filters

Lookup filters restrict which records appear in a lookup field.

Example:

```
Course Status = Active
```

When selecting a course, only **active courses** appear.

Benefits:

- Data quality
- Controlled relationships
- Prevent incorrect selections

---

# Day 4 – UI Customization

### Page Layout

Page layouts control how a record page appears.

They define:

- Fields
- Sections
- Buttons
- Related lists
- Quick actions

Admins use page layouts to **organize information for users**.

---

### Record Types

Record types allow different configurations for the same object.

They control:

- Page layouts
- Picklist values
- Business processes

Example:

Object: **Case**

Record Types:

- Technical Support
- Billing Issue

Each type can have different fields and picklist options.

---

# Day 5 – Activity & Tracking

### Activities

Activities track interactions related to records.

Two main activity types:

| Activity | Purpose |
|------|------|
| Task | Work that needs to be done |
| Event | Scheduled meeting |

Examples:

- Call customer
- Schedule meeting
- Follow-up task

---

### Feed Tracking

Feed tracking records updates and displays them in the **Chatter feed**.

Example:

```
Rahul changed Amount from 5000 to 8000
```

Users can see record changes in real time.

---

### Field History Tracking

Tracks changes made to important fields.

Information stored:

- Old value
- New value
- User who changed it
- Date and time

Limit:

- Maximum **20 fields per object**.

---

# Day 6 – Data Quality

### Duplicate Management

Helps prevent duplicate records.

Two components:

**Matching Rules**

Identify duplicate records.

**Duplicate Rules**

Define what happens when duplicates are detected.

Possible Actions:

- Allow
- Alert user
- Block record creation

---

### Validation Rules

Validation rules enforce **data correctness** before saving records.

Example rule:

```
AND(
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

Meaning:

If opportunity stage is **Closed Won**, then **Amount must not be empty**.

---

# Day 7 – Productivity Tools

### List Views

List views display filtered sets of records.

Examples:

- My Accounts
- My Open Leads
- Opportunities Closing This Month

They help users quickly find relevant records.

---

### My Domain

My Domain provides a **custom Salesforce login URL**.

Example:

```
company.my.salesforce.com
```

Benefits:

- Custom branding
- Required for Lightning Experience
- Enables Single Sign-On (SSO)

---

### Schema Builder

Schema Builder is a **visual tool** used to manage:

- Objects
- Fields
- Relationships

It provides a graphical representation of the Salesforce data model.

---

# Day 8 – Salesforce Ecosystem

### AppExchange

AppExchange is the **official Salesforce marketplace**.

It provides:

- Apps
- Components
- Integrations
- Consulting services

Examples of popular apps:

- DocuSign
- Conga

---

# Day 9 – Users & Communication

### Users

Users are people who log into Salesforce.

Important user fields:

- Username
- Profile
- Role
- License
- Email

Profiles and roles control **permissions and data access**.

---

### Email Templates

Reusable email formats used for automated communication.

Example template:

```
Hello {!Contact.FirstName}
```

Salesforce automatically inserts the contact's name.

---

### Email Alerts

Email alerts automatically send emails when specific conditions occur.

Example:

If **Case Priority = High**, notify the support manager.

---

# Day 10 – Business Processes

### Sales Process

Controls the **Opportunity Stage picklist values**.

Example stages:

- Prospecting
- Qualification
- Proposal
- Negotiation
- Closed Won
- Closed Lost

---

### Support Process

Controls the **Case Status picklist**.

Example statuses:

- New
- Working
- Escalated
- Closed

---

### Lead Process

Controls the **Lead Status picklist**.

Example statuses:

- New
- Contacted
- Qualified
- Converted

---

# Day 11 – Salesforce Apps

### Sales App

The **Sales App** uses standard navigation.

Example tabs:

- Leads
- Accounts
- Contacts
- Opportunities

Best for users who work on **one record at a time**.

---

### Sales Console

The **Sales Console App** is designed for high productivity.

Features:

- Workspace tabs
- Subtabs
- Multiple records open simultaneously
- Faster navigation

Best for **sales teams handling many records**.

---

# Important Interview Table

| Process | Object | Controls |
|------|------|------|
| Sales Process | Opportunity | Stage |
| Support Process | Case | Status |
| Lead Process | Lead | Lead Status |
