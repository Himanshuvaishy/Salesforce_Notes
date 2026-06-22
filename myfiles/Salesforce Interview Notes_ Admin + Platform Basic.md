<img src="https://r2cdn.perplexity.ai/pplx-full-logo-primary-dark%402x.png" style="height:64px;margin-right:32px"/>

# Salesforce Interview Notes: Admin + Platform Basics

Here's a comprehensive, structured explanation of these Salesforce concepts, tailored for admin and platform basics interviews. I've expanded each point with detailed descriptions, real-world examples, key interview tips, and practical insights to help you prepare effectively.

I've formatted this as a complete Markdown file you can copy-paste into a `.md` file (e.g., `salesforce-admin-notes.md`) and download/save for your reference. It includes tables, diagrams, and code-like examples where relevant for quick scanning during interviews.

***

```markdown
# Salesforce Interview Notes: Admin + Platform Basics

Comprehensive notes for Salesforce Admin interviews covering platform fundamentals, data model, customization, security, and automation. **Last Updated: March 2026**.

## Table of Contents
- [1. Salesforce Overview](#1-salesforce-overview)
- [2. Salesforce Architecture Basics](#2-salesforce-architecture-basics)
- [3. Standard vs Custom Objects](#3-standard-vs-custom-objects)
- [4. Fields and Field Types](#4-fields-and-field-types)
- [5. Global Picklist Value Sets](#5-global-picklist-value-sets)
- [6. Dependent Picklists](#6-dependent-picklists)
- [7. Formula Fields](#7-formula-fields)
- [8. Relationships in Salesforce](#8-relationships-in-salesforce)
- [9. Roll-Up Summary Fields](#9-roll-up-summary-fields)
- [10. Lookup Filters](#10-lookup-filters)
- [11. Page Layouts](#11-page-layouts)
- [12. Record Types](#12-record-types)
- [13. Activities](#13-activities)
- [14. Feed Tracking (Chatter)](#14-feed-tracking-chatter)
- [15. Field History Tracking](#15-field-history-tracking)
- [16. Duplicate Management](#16-duplicate-management)
- [17. Validation Rules](#17-validation-rules)
- [18. List Views](#18-list-views)
- [19. My Domain](#19-my-domain)
- [20. Schema Builder](#20-schema-builder)
- [21. AppExchange](#21-appexchange)
- [22. Users](#22-users)
- [23. Email Templates](#23-email-templates)
- [24. Email Alerts](#24-email-alerts)
- [25. Salesforce Security Model](#25-salesforce-security-model)
- [26. Automation Tools](#26-automation-tools)
- [27. Reports and Dashboards](#27-reports-and-dashboards)

## 1. Salesforce Overview
Salesforce is a **cloud-based CRM platform** for managing customer relationships, sales, marketing, support, and automation.

**Key Features:**
- **Multi-tenant architecture**: Shared infrastructure with data isolation.
- **Highly customizable**: No-code/low-code tools for admins.
- **Strong security**: Compliance with GDPR, HIPAA, etc.
- **AppExchange**: 7,000+ apps and components.

**Salesforce Clouds** (Products):
| Cloud              | Primary Use Case                  |
|--------------------|-----------------------------------|
| **Sales Cloud**   | Sales automation, leads/opportunities |
| **Service Cloud** | Customer support, cases/KB       |
| **Marketing Cloud** | Email campaigns, journeys       |
| **Commerce Cloud** | E-commerce storefronts          |
| **Experience Cloud** | Portals/communities             |

**Interview Tip**: Always mention "multi-tenant" and name 3-4 clouds with use cases.

## 2. Salesforce Architecture Basics
**Data Hierarchy** (Top to Bottom):
```

App → Object → Record → Field

```

| Component | Definition | Example |
|-----------|------------|---------|
| **App** | Collection of tabs, objects, pages | Sales App |
| **Object** | Database table (like SQL table) | Account (standard), Custom__c (custom) |
| **Record** | Single row/instance | "ABC Pvt Ltd" (Account record) |
| **Field** | Column/attribute | Name, Phone, Industry |

**Metadata-Driven**: Changes deploy without code downtime.

## 3. Standard vs Custom Objects
| Aspect          | Standard Objects                  | Custom Objects                    |
|-----------------|-----------------------------------|-----------------------------------|
| **Defined By** | Salesforce (pre-built)           | Admins (via Object Manager)      |
| **Examples**   | Account, Contact, Lead, Opportunity, Case | Student__c, Invoice__c |
| **Limits**     | Fixed schema                     | Flexible; up to 2,000/object org |
| **Use Case**   | Core CRM processes               | Business-specific data           |

**Interview Tip**: Custom objects end with `__c`; fields with `__c`.

## 4. Fields and Field Types
Fields store record data. **20+ types** available.

**Common Types** (Grouped):
| Category | Types | Example Use |
|----------|-------|-------------|
| **Text** | Text(255), Text Area(255), Long Text Area(32K), Rich Text | Notes, descriptions |
| **Numeric** | Number, Currency, Percent | Price: $1,000 (Currency) |
| **Date/Time** | Date, Date/Time | Close Date: 2026-03-15 |
| **Boolean** | Checkbox | Is_Active__c (true/false) |
| **Picklist** | Picklist, Multi-Select | Stage: Prospecting, Negotiation |
| **Other** | Email, Phone, URL, Formula | support@company.com |

**Limits**: 500 fields/object; Text(255) most common.

## 5. Global Picklist Value Sets
**Reusable picklists** across objects for consistency.

**Benefits**:
- Centralized: Update once, reflects everywhere.
- Restricted: Enforces standard values.

**Example**:
- Global Set: "Industry" (Tech, Finance, Retail).
- Used in: Account, Lead, Opportunity.

**Setup**: Object Manager → Global Value Sets → New.

## 6. Dependent Picklists
**Controlling Field** dictates **Dependent Field** options.

| Aspect | Details |
|--------|---------|
| **Controlling** | Picklist or Checkbox (up to 300 values) |
| **Dependent** | Picklist or Multi-Select |
| **Example** | Country (USA, India) → State (CA, TX; Delhi, Mumbai) |

**Purpose**: Data accuracy, guided entry. **Limit**: 10 dependencies/field.

## 7. Formula Fields
**Read-only fields** with calculated values using functions.

**Characteristics**:
- Auto-recalculates on record changes.
- References other fields, functions, constants.

**Common Functions**:
| Function | Example |
|----------|---------|
| `IF(condition, true, false)` | `IF(Amount > 10000, "High", "Low")` |
| `TEXT()` | `TEXT(CloseDate)` → "2026-03-15" |
| `TODAY()` | Days open: `CloseDate - TODAY()` |
| `ISPICKVAL(Picklist, "Value")` | `ISPICKVAL(StageName, "Closed Won")` |

**Full Example**:
```

IF(AND(Amount > 5000, ISPICKVAL(StageName, "Closed Won")), "VIP Deal", "Standard")

```

## 8. Relationships in Salesforce
Link objects for data association.

| Relationship | Strength | Key Features | Example |
|--------------|----------|--------------|---------|
| **Lookup** | Loose | Optional parent; no security inheritance | Contact → Account |
| **Master-Detail** | Tight | Required parent; rolls up data; cascade delete | Custom Order__c → Account (Master) |

**Hierarchy Limit**: 5 levels deep.

## 9. Roll-Up Summary Fields
**Master-Detail only**. Aggregates child records on parent.

| Function | Description | Example |
|----------|-------------|---------|
| COUNT | # of child records | # Open Opportunities |
| SUM | Total numeric | Total Opp Amount: $50K |
| MIN/MAX | Extremes | Highest Amount: $10K |
| AVG | Average | Avg Deal Size |

**Setup**: On parent object, Master-Detail field → New Roll-Up.

## 10. Lookup Filters
**Restrict lookup search results** with conditions.

**Example**:
- Student__c.Course__c lookup → Filter: `Status__c = 'Active'`.
- Result: Only active courses show.

**Features**: AND/OR logic, up to 5 filters.

## 11. Page Layouts
**Control record page UI** for different users/profiles.

**Elements**:
- Fields, sections, related lists.
- Buttons, quick actions.
- Compact layouts (mobile/search).

**Assignment**: Profile/Record Type based. **Limit**: 50 layouts/object.

## 12. Record Types
**Customize business processes** per record type.

**Controls**:
- Page Layouts.
- Picklist values.
- Processes (Path, required fields).

**Example** (Case):
| Record Type | Page Layout | Picklist Values |
|-------------|-------------|-----------------|
| Technical | Tech fields | Priority: P1-P4 |
| Billing | Billing fields | Type: Refund |

## 13. Activities
Track interactions: **Task** (to-do) vs **Event** (calendar).

**Features**:
- Log a Call, New Task, New Event.
- Activity Timeline on records.
- Related to: Leads, Contacts, etc.

**Limits**: 50K activities/user lifetime.

## 14. Feed Tracking (Chatter)
**Chatter feed** shows record updates.

**Tracked Changes**:
- Field edits: "Amount changed from $5K to $8K by Rahul".
- WhoId/WhatId updates.

**Actions**: Like, comment, @mention, follow.

**Enable**: Object → Feed Tracking → Select fields (up to 20).

## 15. Field History Tracking
**Audit trail** for field changes.

**Stores**:
- Old/New Value, User, Date/Time.

**Setup**: Object → Set History Tracking → Up to 20 fields + 60 System Audit Fields.

**View**: History related list or Field History report.

## 16. Duplicate Management
**Prevent/block duplicates**.

| Component | Purpose |
|-----------|---------|
| **Matching Rules** | Define match criteria (e.g., Email exact, Name fuzzy) |
| **Duplicate Rules** | Action: Alert, Block, Allow (on Create/Edit) |

**Example**: Block if Email matches existing Contact.

## 17. Validation Rules
**Enforce logic** pre-save. **TRUE = Error**.

**Syntax**:
```

AND(
ISPICKVAL(StageName, "Closed Won"),
ISBLANK(Amount)
)

```
**Error Message**: "Amount required for Closed Won."

**Limits**: 500/org; executes before triggers.

## 18. List Views
**Personal/filtered record lists**.

**Features**:
- Filters (e.g., My Open Opportunities).
- Inline editing, charts.
- Sharing: Private/Public.

**Examples**: "My Leads", "Closing This Month".

## 19. My Domain
**Custom URL** for your org (e.g., `company.my.salesforce.com`).

**Benefits**:
- Branding, SSO required.
- Lightning components, custom tabs.

**Setup**: Setup → My Domain → Deploy.

## 20. Schema Builder
**Visual data modeler**.
- Drag/drop objects/fields/relationships.
- View entire schema graphically.
- Quick create fields/objects.

**Access**: Setup → Schema Builder.

## 21. AppExchange
**Salesforce marketplace** (appexchange.salesforce.com).
- Apps (e.g., DocuSign), Components, Consultants.
- **Managed Packages**: Upgradable, namespaced.

**Install**: Free/Paid; security review for managed.

## 22. Users
**People accessing Salesforce**.

**Key Fields**:
| Field | Purpose |
|-------|---------|
| Username | Unique login (email-like) |
| Profile | Permissions (System Admin, etc.) |
| Role | Hierarchy for sharing |
| License | Edition limits (Salesforce, Platform) |

**Deactivate** vs Delete (keep data).

## 23. Email Templates
**Reusable emails** with merge fields.

**Example** (HTML):
```

Hello {!Contact.FirstName},

Welcome!

```

**Types**: Text, HTML, Custom (Visualforce).

## 24. Email Alerts
**Auto-send** from workflows/flows.

**Setup**: Workflow → Email Alert → Template + Recipients.

**Limits**: 5K/day/org.

## 25. Salesforce Security Model
**Layered access** (Most → Least Restrictive):
```

1. OWD (Private/Public)
↓
2. Role Hierarchy
↓
3. Sharing Rules
↓
4. Manual Sharing
↓
5. Profiles/Permission Sets (CRUD/FLS)
```

**OWD Options**: Private, Public Read Only, Public Read/Write.

## 26. Automation Tools
**Evolution**:
| Tool | Status | Use Case |
|------|--------|----------|
| Workflow Rules | Retired | Simple field updates |
| Process Builder | Retired | Multi-step |
| **Flow Builder** | Current | Complex logic, screens, loops |

**Flow Types**: Screen, Record-Triggered, Scheduled.

## 27. Reports and Dashboards
**Reports** (Data Analysis):
| Type | Description |
|------|-------------|
| Tabular | Simple list |
| Summary | Groups, charts |
| Matrix | Cross-tab (time vs region) |
| Joined | Multi-object |

**Dashboards**: Visual components (charts, gauges) from reports. **Dynamic Dashboards**: Running user context.

---

**Quick Interview Prep**:
- Practice Schema Builder walkthrough.
- Know security layers order.
- Formula examples ready.
- Differences: Lookup vs MD, Standard vs Custom.

**Resources**: Trailhead (Admin Beginner), Schema Builder demos.
```


***

Sales Process in Salesforce (Opportunity Stage Control)
1. What is a Sales Process?

In Salesforce, a Sales Process is used to define and control the Stage values in the Opportunity object.

It determines which Stage picklist values are available for an Opportunity.

The Stage field represents the progress of a deal in the sales pipeline.

Example Opportunity Stages:

Prospecting
Qualification
Proposal
Negotiation
Closed Won
Closed Lost

Each stage represents a step in the sales cycle.

2. Why We Use Sales Process

Different organizations may have different sales workflows.

Sales Process helps companies:

Standardize the sales cycle

Control Opportunity stage values

Track sales pipeline progress

Improve sales reporting

Customize stages for different sales scenarios

Example

A Software company may use:

Prospecting
Demo
Proposal
Negotiation
Closed Won
Closed Lost

A Hardware company may use:

Inquiry
Quotation
Order Confirmed
Delivered
Closed Won
Closed Lost

Sales Process allows Salesforce to support different sales pipelines.

3. Real Business Scenario

Object:

Opportunity

Company sells two product types:

Software
Hardware

They create two Sales Processes.

Software Sales Process
Prospecting
Demo
Proposal
Negotiation
Closed Won
Closed Lost
Hardware Sales Process
Inquiry
Quotation
Order Confirmed
Delivered
Closed Won
Closed Lost

These processes are assigned to different Record Types.

4. How Sales Process Works

Sales Process works together with Record Types.

Flow:

Opportunity Object
       ↓
Record Type
       ↓
Sales Process
       ↓
Stage Picklist Values

Example:

Opportunity
 ↓
Record Type: Software Deal
 ↓
Sales Process: Software Sales
 ↓
Stage values shown
5. How to Create a Sales Process (Step-by-Step)
Step 1

Go to Setup

Step 2

Search for

Sales Processes
Step 3

Click

New
Step 4

Enter details

Example:

Sales Process Name: Software Sales Process
Step 5

Select Opportunity Stage values.

Example:

Prospecting
Demo
Proposal
Negotiation
Closed Won
Closed Lost
Step 6

Click

Save

Sales Process is created.

6. Assign Sales Process to Record Type

Sales Process is linked to Opportunity Record Types.

Steps:

Go to Object Manager

Open Opportunity

Click Record Types

Create or edit record type

Select Sales Process

Example:

Record Type: Software Deal
Sales Process: Software Sales Process

Now the Opportunity will show only those stage values.

7. Important Points

Sales Process applies only to Opportunity object

It controls the Stage picklist values

Works with Record Types

Helps track sales pipeline progress

8. Interview Answer (Short)

Sales Process in Salesforce defines the stages available in the Opportunity Stage picklist and allows organizations to customize their sales cycle. It works with Record Types to display specific stage values for different sales processes.


Support Process in Salesforce (Case Status Control)
1️⃣ What is a Support Process?

In Salesforce within Salesforce Lightning Experience, a Support Process is used to control which values appear in the Case Status picklist.

The Case Status field represents the current state of a customer support issue.

Example Case Status values:

New
Working
Escalated
Pending
Closed

A Support Process defines which of these statuses are available for different types of cases.

2️⃣ Why We Use Support Process

Different organizations may handle different types of support cases.

Support Process allows companies to:

Customize case workflows

Control status values

Track support progress

Standardize support operations

Example:

A company may have two types of support cases:

Technical Support
Billing Support

Each type may have different status values.

3️⃣ Example Real Scenario

Object:

Case

Company has two support teams.

Technical Support Process
New
Working
Escalated
Pending Customer
Closed
Billing Support Process
New
Under Review
Waiting Payment
Resolved
Closed

Each process shows different status options.

4️⃣ How Support Process Works

Support Process works together with Record Types.

Flow:

Case Object
      ↓
Record Type
      ↓
Support Process
      ↓
Case Status Picklist Values

Example:

Case
 ↓
Record Type: Technical Support
 ↓
Support Process: Technical Support Process
 ↓
Status values shown
5️⃣ How to Create Support Process (Step-by-Step)
Step 1

Go to Setup

Step 2

Search for:

Support Processes
Step 3

Click

New
Step 4

Enter process details.

Example:

Support Process Name: Technical Support Process
Step 5

Select Case Status values.

Example:

New
Working
Escalated
Pending Customer
Closed
Step 6

Click

Save

The Support Process is created.

6️⃣ Assign Support Process to Record Type

Support Process is assigned to Case Record Types.

Steps:

Go to Object Manager

Select Case

Click Record Types

Create or edit a record type

Select the Support Process

Example:

Record Type: Technical Support
Support Process: Technical Support Process

Now only selected status values appear for that case type.

7️⃣ Simple Diagram
Case Object
     ↓
Record Type
     ↓
Support Process
     ↓
Status Picklist Values

Example:

Case
 ↓
Technical Support
 ↓
Technical Support Process
 ↓
New → Working → Escalated → Closed
8️⃣ Important Points

Support Process applies only to Case object

Controls Case Status picklist

Used with Record Types

Helps manage support workflows

9️⃣ Interview Answer (Short)

A Support Process in Salesforce defines the Case Status picklist values used in the Case object. It allows organizations to customize their customer support workflow and is assigned through Case Record Types.

💡 Quick Interview Tip

Interviewers often ask these together:

Process	Object	Controls
Sales Process	Opportunity	Stage picklist
Support Process	Case	Status picklist
Lead Process	Lead	Lead Status picklist



Lead Process in Salesforce (Lead Status Control)
1️⃣ What is a Lead Process?

In Salesforce within Salesforce Lightning Experience, a Lead Process is used to control the values available in the Lead Status picklist.

The Lead Status field shows the current stage of a lead in the sales qualification process.

Example Lead Status values:

Open
Contacted
Qualified
Unqualified
Converted

A Lead Process determines which of these status values appear for different types of leads.

2️⃣ Why We Use Lead Process

Different companies may follow different lead qualification processes.

Lead Process allows organizations to:

Control lead status values

Standardize lead qualification workflow

Track lead progress

Customize lead stages for different teams

Example:

A company may have two types of leads:

Online Leads
Partner Leads

Each may follow different status stages.

3️⃣ Example Real Scenario

Object:

Lead

Company receives leads from two sources.

Online Lead Process
New
Contacted
Demo Scheduled
Qualified
Converted
Partner Lead Process
New
Partner Review
Qualified
Converted
Rejected

Each process shows different lead status values.

4️⃣ How Lead Process Works

Lead Process works together with Lead Record Types.

Flow:

Lead Object
     ↓
Record Type
     ↓
Lead Process
     ↓
Lead Status Picklist Values

Example:

Lead
 ↓
Record Type: Online Lead
 ↓
Lead Process: Online Lead Process
 ↓
Status values displayed
5️⃣ How to Create Lead Process (Step-by-Step)
Step 1

Go to Setup

Step 2

Search for:

Lead Processes
Step 3

Click

New
Step 4

Enter details

Example:

Lead Process Name: Online Lead Process
Step 5

Select Lead Status values.

Example:

New
Contacted
Demo Scheduled
Qualified
Converted
Step 6

Click

Save

Lead Process is created.

6️⃣ Assign Lead Process to Record Type

Lead Process is assigned through Lead Record Types.

Steps:

1️⃣ Go to Object Manager
2️⃣ Select Lead
3️⃣ Click Record Types
4️⃣ Create or edit a record type
5️⃣ Select the Lead Process

Example:

Record Type: Online Lead
Lead Process: Online Lead Process

Now only selected Lead Status values appear.

7️⃣ Simple Diagram
Lead Object
     ↓
Record Type
     ↓
Lead Process
     ↓
Lead Status Picklist

Example:

Lead
 ↓
Online Lead
 ↓
Online Lead Process
 ↓
New → Contacted → Qualified → Converted
8️⃣ Important Points

Lead Process applies only to Lead object

Controls Lead Status picklist

Used with Record Types

Helps manage lead qualification workflow

9️⃣ Interview Answer (Short)

A Lead Process in Salesforce defines the Lead Status picklist values used in the Lead object. It allows organizations to customize their lead qualification stages and is assigned through Lead Record Types.

✅ Important Interview Table

Process	Object	Controls
Sales Process	Opportunity	Stage
Support Process	Case	Status
Lead Process	Lead	Lead Status


