# Compact Layout and Highlight Panel in Salesforce Lightning

In Salesforce Lightning, **Compact Layout** and the **Highlight Panel** are used to quickly display the **most important information of a record at the top of the record page**.

These components help users quickly understand key details without scrolling through the entire record.

---

# 1. Compact Layout

A **Compact Layout** controls which **fields appear in the Highlight Panel** of a record.

It shows a small summary of important fields when a record is opened.

### Purpose

The main purpose of a compact layout is to display **key information about a record in a compact format**.

### Example

For an **Account Object**, a compact layout might show:

- Account Name
- Industry
- Phone
- Account Owner

These fields appear at the **top of the record page**.

---

## Key Characteristics

- Displays **important fields at the top of the record**
- Shows **up to 10 fields**
- Used mainly in the **Highlight Panel**
- Helps users quickly identify record details

---

# 2. Highlight Panel

The **Highlight Panel** is the **top section of a record page** in Salesforce Lightning.

It displays:

- Key fields from the **Compact Layout**
- Important actions like **Edit, Delete, Clone**
- Quick actions such as **Log Call or New Task**

---

## What the Highlight Panel Shows

1. Record name
2. Key fields from the **Compact Layout**
3. Action buttons
4. Path (if enabled)
5. Activity actions

---

# Example

When opening an **Opportunity record**, the Highlight Panel might display:

| Field | Value |
|------|------|
Opportunity Name | ABC Deal |
Amount | $50,000 |
Stage | Negotiation |
Close Date | 30 Nov |

All these values are controlled by the **Compact Layout**.

---

# Relationship Between Compact Layout and Highlight Panel

```
Compact Layout
      ↓
Controls
      ↓
Highlight Panel
```

Meaning:

The **fields configured in Compact Layout appear in the Highlight Panel**.

---

# 3. How to Create or Edit Compact Layout

### Step 1

Go to:

```
Setup → Object Manager
```

---

### Step 2

Select the object.

Example:

```
Account
Opportunity
Contact
```

---

### Step 3

Click:

```
Compact Layouts
```

---

### Step 4

Click:

```
New
```

Add important fields.

Example fields:

- Name
- Owner
- Status
- Amount

Save.

---

### Step 5

Assign the Compact Layout.

Click:

```
Compact Layout Assignment
```

Choose the layout you created.

---

# Example Scenario

Requirement:

Sales managers want to see **Opportunity Amount and Stage immediately** when opening a record.

Solution:

Add fields in **Compact Layout**:

- Opportunity Name
- Amount
- Stage
- Close Date

Now these fields appear in the **Highlight Panel**.

---

# Quick Comparison

| Feature | Compact Layout | Highlight Panel |
|------|------|------|
Purpose | Defines important fields | Displays important record info |
Location | Setup configuration | Record page UI |
Fields Limit | Up to 10 fields | Shows fields from compact layout |

---

# Key Points

- Compact Layout defines **which fields appear at the top of the record page**
- Highlight Panel **displays those fields**
- Helps users **quickly view important information**

---

# Interview Tip

A very common Salesforce interview question:

**Q: What controls the fields shown in the Highlight Panel?**

Answer:

**Compact Layout controls the fields shown in the Highlight Panel in Salesforce Lightning.**


# Global Action to Create Record in Salesforce Lightning Experience

## 1. What is a Global Action

A **Global Action** in Salesforce is a type of **quick action** that allows users to create a record **from anywhere in Salesforce**, without navigating to a specific object page.

Global actions are accessible from the **Global Actions Menu**, which appears as the **"+" (Create) button in the Salesforce Lightning header**.

Unlike **Object-Specific Actions**, global actions are **not tied to a particular object page**.

---

## 2. Why We Use Global Actions

Global actions are used to **increase productivity** by allowing users to quickly create records without navigating through multiple pages.

### Benefits

- Faster record creation
- Accessible from anywhere in Salesforce
- Improves user productivity
- Simplifies common tasks
- Reduces navigation time

---

## Example Scenario

Suppose a **sales representative is working on an Account page** but needs to quickly create a **Task**.

Instead of navigating to:

```
Task → New Task
```

They can simply click:

```
Global Actions (+) → New Task
```

This allows quick record creation without leaving the current page.

---

## 3. Types of Global Actions

Common types of global actions include:

| Action Type | Description |
|-------------|-------------|
| Create Record | Creates a new record of a specific object |
| Log a Call | Quickly log a phone call |
| Send Email | Send an email directly |
| Custom Action | Custom functionality defined by admins |

Example:

```
New Lead
New Contact
New Task
Log a Call
```

---

## 4. How Global Action Works

Flow of Global Action:

```
User clicks "+" icon
        ↓
Selects Global Action
        ↓
Quick action layout opens
        ↓
User fills required fields
        ↓
Record is created
```

This process allows **fast record creation from anywhere in the system**.

---

## 5. How to Create a Global Action (Step-by-Step)

### Step 1

Go to:

```
Setup → Global Actions
```

---

### Step 2

Click:

```
New Action
```

---

### Step 3

Configure the action.

Example configuration:

```
Action Type: Create a Record
Target Object: Contact
Label: New Contact
```

Click **Save**.

---

### Step 4

Configure the **Action Layout**.

Add fields you want users to fill when creating the record.

Example fields:

```
First Name
Last Name
Email
Phone
```

Save.

---

### Step 5

Add the Global Action to the Global Publisher Layout.

Go to:

```
Setup → Global Actions → Publisher Layouts
```

Edit the layout and add the new action.

Save.

---

## 6. Example Use Case

A company wants users to **create Leads quickly from anywhere in Salesforce**.

Solution:

Create a **Global Action for Lead creation**.

Now users can create leads directly from:

```
Global Actions Menu (+)
```

---

## 7. Global Action vs Object-Specific Action

| Feature | Global Action | Object-Specific Action |
|--------|--------------|------------------------|
Scope | Available everywhere | Available only on a specific object |
Navigation | Accessible from global menu | Appears on object record page |
Example | Create Lead from anywhere | Create Contact from Account |

---

## 8. Key Points

- Global actions allow users to **create records quickly from anywhere in Salesforce**.
- They appear in the **Global Actions Menu (+ icon)**.
- They are configured from **Setup → Global Actions**.
- They improve **user productivity and efficiency**.

---

## Interview Tip

A common Salesforce interview question:

**Q: What is the difference between Global Action and Object-Specific Action?**

**Answer:**

Global actions can be used **from anywhere in Salesforce**, while object-specific actions are **available only on a particular object's record page**.
# Quick Actions in Salesforce Lightning Experience

Quick Actions allow users to **perform common tasks quickly** from a record page without navigating through multiple screens.

Common tasks include:

- Create a record
- Update a record
- Log a call
- Send email

Quick actions improve **productivity and user experience** by reducing navigation time.

---

# 1. Update a Record Using Quick Action

## What is Update a Record Quick Action

An **Update a Record Quick Action** allows users to update specific fields of a record directly from the record page using a **simplified layout**.

Instead of opening the full record edit page, users can quickly update important fields.

---

## Why We Use Update Record Quick Action

Benefits:

- Faster updates
- Less navigation
- Simplified interface
- Improves user productivity
- Shows only important fields

---

## Example Scenario

A sales manager wants users to quickly update the **Opportunity Stage and Amount**.

Instead of editing the entire record:

```
Open Opportunity → Edit → Update fields
```

Users can click a **Quick Action**:

```
Update Opportunity
```

Then update only:

- Stage
- Amount
- Close Date

---

## How Update Record Quick Action Works

```
User opens record
        ↓
Clicks Update Quick Action
        ↓
Quick Action layout opens
        ↓
User updates fields
        ↓
Record is updated
```

---

## How to Create Update Record Quick Action

### Step 1

Go to:

```
Setup → Object Manager
```

---

### Step 2

Select the object.

Example:

```
Opportunity
Account
Case
```

---

### Step 3

Click:

```
Buttons, Links, and Actions
```

---

### Step 4

Click:

```
New Action
```

Configuration example:

```
Action Type: Update a Record
Label: Update Opportunity
```

Click **Save**.

---

### Step 5

Customize the **Quick Action Layout**.

Add fields you want users to update.

Example:

```
Stage
Amount
Close Date
```

Save.

---

### Step 6

Add the action to **Page Layout**.

Go to:

```
Page Layouts → Edit Layout
```

Add the action under:

```
Salesforce Mobile and Lightning Experience Actions
```

Save.

---

# 2. Send Email Through Quick Action

## What is Send Email Quick Action

The **Send Email Quick Action** allows users to send emails directly from a record page.

It helps users communicate with customers without leaving the Salesforce interface.

This action is commonly used in:

- Sales
- Customer support
- Service teams

---

## Why We Use Send Email Quick Action

Benefits:

- Faster communication
- No need to open email application
- Email automatically linked to the record
- Improves productivity
- Maintains communication history

---

## Example Scenario

A support agent is viewing a **Case record** and wants to send an update to the customer.

Instead of:

```
Open email application → compose email
```

The agent clicks:

```
Send Email
```

The email is sent and automatically **logged in the activity timeline**.

---

## How Send Email Quick Action Works

```
User opens record
        ↓
Clicks Send Email Quick Action
        ↓
Email compose window opens
        ↓
User enters message
        ↓
Email is sent
        ↓
Email activity saved on record
```

---

## How to Enable Send Email Quick Action

### Step 1

Go to:

```
Setup → Object Manager
```

---

### Step 2

Select the object.

Example:

```
Case
Contact
Opportunity
Account
```

---

### Step 3

Click:

```
Buttons, Links, and Actions
```

---

### Step 4

Find or create action:

```
Send Email
```

If not available, create a new action.

Example configuration:

```
Action Type: Send Email
Label: Send Email
```

---

### Step 5

Add the action to **Page Layout**.

Go to:

```
Page Layouts
```

Add **Send Email** to:

```
Salesforce Mobile and Lightning Experience Actions
```

Save.

---

# Quick Comparison

| Feature | Update Record Quick Action | Send Email Quick Action |
|------|------|------|
Purpose | Update fields quickly | Send emails from record page |
Navigation | No need to open edit page | No need to open email app |
Usage | Modify record data | Communicate with customers |

---

# Key Points

- Quick Actions improve **speed and productivity**
- They use **Quick Action Layouts**
- They appear on the **record page and highlight panel**
- Send Email actions automatically **log activities**

---

# Interview Tip

Common question:

**Q: What is the benefit of Quick Actions in Salesforce?**

Answer:

Quick actions allow users to **perform common tasks like creating records, updating records, or sending emails quickly without navigating away from the current page**, improving productivity.

# Path Setting for an Object and Record Type in Salesforce Lightning Experience

## 1. What is Path in Salesforce

**Path** in Salesforce Lightning is a visual guide that helps users follow the **stages of a business process**.

It appears at the **top of a record page** and shows the **current stage or status of the record**.

Path is commonly used for:

- Opportunity stages
- Lead status
- Case status

It also provides **key fields and guidance for success** at each stage.

---

# Example of Path

Opportunity stages might appear like this:

```
Prospecting → Qualification → Proposal → Negotiation → Closed Won
```

The **current stage is highlighted**, helping users track progress easily.

---

# 2. Why We Use Path

Path improves **process visibility and user productivity**.

### Benefits

- Visual representation of the sales or service process
- Helps users follow the correct steps
- Displays important fields at each stage
- Provides guidance and tips
- Improves data consistency

---

# Example Scenario

A sales team manages opportunities through different stages.

Without Path:

Users may forget which fields must be filled.

With Path:

Salesforce shows **important fields and guidance for each stage**.

Example:

Stage: **Qualification**

Key Fields:

- Opportunity Amount
- Close Date
- Lead Source

Guidance:

```
Confirm customer budget and decision timeline.
```

---

# 3. Path Components

Path has three main components.

| Component | Description |
|------|------|
| Stages | Steps in a business process |
| Key Fields | Important fields users should complete |
| Guidance for Success | Tips or instructions for users |

---

# 4. Path for Object and Record Type

Path can be configured for:

- A specific **Object**
- A specific **Record Type**

This allows different business processes for different record types.

Example:

Object: **Opportunity**

Record Types:

- New Business
- Existing Customer

Each record type can have **different stages and guidance**.

---

# 5. How Path Works

```
Record Page Opens
       ↓
Salesforce reads Object + Record Type
       ↓
Path configuration loads
       ↓
Current stage highlighted
       ↓
Key fields and guidance displayed
```

---

# 6. How to Enable Path (Step-by-Step)

## Step 1

Go to:

```
Setup → Path Settings
```

---

## Step 2

Enable the feature.

Check:

```
Enable Path
```

Click **Save**.

---

## Step 3

Click:

```
New Path
```

---

## Step 4

Configure Path settings.

Example:

```
Path Name: Opportunity Sales Path
Object: Opportunity
Record Type: New Business
Picklist Field: Stage
```

Click **Next**.

---

## Step 5

Define stages.

Example:

```
Prospecting
Qualification
Proposal
Negotiation
Closed Won
```

---

## Step 6

Add **Key Fields** for each stage.

Example:

Stage: Qualification

Key Fields:

```
Amount
Close Date
Lead Source
```

---

## Step 7

Add **Guidance for Success**.

Example:

```
Confirm customer budget and timeline before moving to proposal stage.
```

---

## Step 8

Activate the Path.

Click:

```
Activate
```

Save.

---

# 7. Example Use Case

Company Requirement:

Sales team must follow defined stages when managing opportunities.

Solution:

Create **Path for Opportunity Object**.

Stages:

```
Prospecting → Qualification → Proposal → Negotiation → Closed Won
```

Each stage displays:

- Key fields
- Sales guidance

---

# 8. Path vs Sales Process

| Feature | Path | Sales Process |
|------|------|------|
Purpose | Visual guidance for stages | Controls stage picklist values |
Location | Record page UI | Backend configuration |
Function | Helps users follow process | Defines available stages |

---

# 9. Key Points

- Path is a **visual representation of business stages**.
- It appears at the **top of the record page**.
- It shows **key fields and guidance for success**.
- It can be configured **per object and record type**.

---

# Interview Tip

Common Salesforce Interview Question:

**Q: What is Path in Salesforce?**

Answer:

Path is a **visual tool in Salesforce Lightning that guides users through different stages of a business process while displaying key fields and guidance for success.**

# Lightning App Page, Home Page, and Record Page in Salesforce Lightning

Salesforce Lightning provides **different types of pages** that help customize the user interface using the **Lightning App Builder**.

The three main page types are:

- Home Page
- App Page
- Record Page

These pages allow administrators to **customize the layout, components, and user experience**.

---

# 1. Lightning Home Page

## What is Lightning Home Page

The **Home Page** is the **default landing page** users see after logging into Salesforce.

It provides a **personalized dashboard** showing important information for the logged-in user.

---

## Why We Use Home Page

The Home Page helps users quickly see:

- Tasks due today
- Upcoming events
- Performance metrics
- Assistant notifications
- Recent records

It helps users **start their work efficiently**.

---

## Example Components on Home Page

Typical components include:

- Assistant
- Events
- Tasks
- Performance Chart
- Recent Items

Example view:

```
Home Page
 ├── Assistant (reminders and alerts)
 ├── Events (meetings and calls)
 ├── Tasks (tasks due today)
 └── Performance Chart (sales performance)
```

---

## How to Customize Home Page

Step 1

```
Setup → Lightning App Builder
```

Step 2

```
Click New → Home Page
```

Step 3

Add components such as:

- Assistant
- Tasks
- Events
- Visualforce
- Custom components

Step 4

Save and **Activate** the page.

---

# 2. Lightning App Page

## What is Lightning App Page

A **Lightning App Page** is a custom workspace created for a **specific Salesforce app**.

It allows administrators to organize **multiple components in one workspace**.

---

## Why We Use App Pages

App Pages help users access **multiple tools and data in one place**.

Benefits:

- Better productivity
- Centralized workspace
- Easy navigation
- Customizable layout

---

## Example Scenario

A sales team needs a dashboard showing:

- Opportunities
- Tasks
- Reports
- Performance metrics

Instead of navigating to different tabs, all components can appear on **one App Page**.

Example:

```
Sales App Page
 ├── Opportunities List
 ├── Performance Dashboard
 ├── Tasks
 └── Reports
```

---

## How to Create App Page

Step 1

```
Setup → Lightning App Builder
```

Step 2

```
Click New → App Page
```

Step 3

Select a **layout template**.

Examples:

- One Region
- Two Regions
- Three Regions

Step 4

Add components like:

- Reports
- Visualforce
- List Views
- Rich Text
- Custom components

Step 5

Save and **Assign to an App**.

Example:

```
Sales App
Service App
```

---

# 3. Lightning Record Page

## What is Lightning Record Page

A **Record Page** is the page used to **view and manage individual records**.

It displays the **record details, related lists, and activities**.

Record pages can be customized to show different components.

---

## Why We Use Record Page

Benefits:

- Displays record information clearly
- Allows customization of record layouts
- Improves user productivity
- Shows important related data

---

## Example Record Page Structure

Example: Opportunity Record Page

```
Opportunity Record Page
 ├── Highlight Panel
 ├── Path
 ├── Record Details
 ├── Activity Timeline
 └── Related Lists
```

---

## Components Commonly Used

Common components on record pages:

- Record Detail
- Highlights Panel
- Related Record
- Related Lists
- Activity Timeline
- Custom Lightning Components

---

## How to Create Record Page

Step 1

```
Setup → Lightning App Builder
```

Step 2

```
Click New → Record Page
```

Step 3

Select the **object**.

Example:

```
Account
Contact
Opportunity
Case
```

Step 4

Choose layout template.

Step 5

Add components like:

- Record Detail
- Related Lists
- Activities
- Tabs
- Custom components

Step 6

Save and **Activate** the page.

---

# Quick Comparison

| Page Type | Purpose | Scope |
|------|------|------|
| Home Page | Landing page for users | Personalized view |
| App Page | Workspace for an app | App-specific |
| Record Page | Page for viewing records | Object-specific |

---

# Key Points

- **Home Page** is the user’s default landing page.
- **App Page** provides a custom workspace for an application.
- **Record Page** displays details of individual records.

All these pages can be customized using the **Lightning App Builder**.

---

# Interview Tip

Common Salesforce Interview Question:

**Q: What is the difference between Home Page, App Page, and Record Page?**

Answer:

- **Home Page** is the default landing page showing user-specific information.
- **App Page** is a customizable workspace designed for a specific app.
- **Record Page** displays and manages individual object records.

All three pages are customized using **Lightning App Builder**.


# Create Custom Link on Lightning Record Page in Salesforce

## 1. What is a Custom Link

A **Custom Link** in Salesforce is a clickable link that allows users to **navigate to an external website, internal Salesforce page, or perform a specific action** directly from a record page.

Custom links are created to provide **quick access to related resources or functionality** from a record.

Example:

A link on an **Account record page** that opens:

- Company website
- Google search for the account name
- External CRM system
- Custom Salesforce page

---

# 2. Why We Use Custom Links

Custom links improve **user productivity and navigation** by providing quick access to important resources.

### Benefits

- Quick navigation to external systems
- Easy access to related resources
- Reduces manual searching
- Improves workflow efficiency

---

## Example Scenario

Suppose a sales representative wants to **search the company name on Google** from an Account record.

Instead of copying the name and opening Google manually, a **custom link can automatically open Google search with the account name**.

Example URL:

```
https://www.google.com/search?q={!Account.Name}
```

When the user clicks the link, Salesforce opens Google search for that account.

---

# 3. Types of Custom Links

Salesforce supports different types of custom links.

| Type | Description |
|-----|-------------|
| URL Link | Opens external websites |
| Salesforce Page Link | Opens another Salesforce page |
| JavaScript Link | Executes JavaScript (not recommended in Lightning) |

Most commonly used type:

```
URL Link
```

---

# 4. How Custom Link Works

Flow:

```
User opens Record Page
        ↓
Clicks Custom Link
        ↓
Salesforce processes URL
        ↓
External page or Salesforce page opens
```

Custom links can also use **merge fields** to dynamically pass record data.

Example:

```
{!Account.Name}
```

---

# 5. How to Create Custom Link (Step-by-Step)

## Step 1

Go to:

```
Setup → Object Manager
```

---

## Step 2

Select the object.

Example:

```
Account
Contact
Opportunity
Case
```

---

## Step 3

Click:

```
Buttons, Links, and Actions
```

---

## Step 4

Click:

```
New Button or Link
```

---

## Step 5

Fill the configuration fields.

Example:

```
Label: Search Company on Google
Name: Google_Search
Display Type: Detail Page Link
Behavior: Display in new window
Content Source: URL
```

---

## Step 6

Enter the URL.

Example:

```
https://www.google.com/search?q={!Account.Name}
```

Save.

---

## Step 7

Add the Custom Link to the Page Layout.

Go to:

```
Page Layouts → Edit Layout
```

Add the custom link to:

```
Custom Links section
```

Save.

---

# 6. Example Use Cases

### Example 1 – Google Search

```
https://www.google.com/search?q={!Account.Name}
```

Search the account name on Google.

---

### Example 2 – LinkedIn Search

```
https://www.linkedin.com/search/results/all/?keywords={!Contact.Name}
```

Search contact on LinkedIn.

---

### Example 3 – External CRM System

```
https://externalcrm.com/customer?id={!Account.Id}
```

Open customer record in external system.

---

# 7. Important Notes for Lightning Experience

- JavaScript buttons are **not supported in Lightning Experience**
- Use **Quick Actions, Lightning Components, or Flows** instead
- Custom links should typically use **URL type**

---

# 8. Key Points

- Custom links allow users to **navigate quickly to external or internal resources**.
- They can include **merge fields to pass record data**.
- Created from **Buttons, Links, and Actions in Object Manager**.
- Added to **Page Layouts to appear on record pages**.

---

# Interview Tip

Common Salesforce Interview Question:

**Q: What is a Custom Link in Salesforce?**

Answer:

A Custom Link is a **clickable URL created on an object that allows users to navigate to external websites or internal Salesforce pages using dynamic record data.**

