```js 
# Lock Opportunity Once It Is Closed Using Validation Rule in Salesforce

## 1. What is Locking an Opportunity

Locking an opportunity means **preventing users from editing the opportunity record after it reaches a closed stage**.

Closed stages usually include:

- Closed Won
- Closed Lost

Once the opportunity is closed, the record should **not be modified** to maintain **data integrity and accurate reporting**.

This can be implemented using a **Validation Rule**.

---

# 2. Why We Lock Opportunities

Locking closed opportunities helps maintain **data accuracy and business process integrity**.

### Benefits

- Prevents accidental edits after deal completion
- Maintains accurate revenue reporting
- Ensures finalized data remains unchanged
- Improves audit and compliance

---

## Example Scenario

A company rule states:

> Once an opportunity is **Closed Won or Closed Lost**, users should not be able to edit the record.

If a user tries to change any field after closing the opportunity, Salesforce should **display an error message and prevent saving**.

---

# 3. How Validation Rule Works

Validation rules trigger when the **formula evaluates to TRUE**.

For locking opportunities, the rule checks:


If Stage = Closed Won or Closed Lost
AND
User tries to edit the record


Then Salesforce **blocks the update**.

--

# 4. Validation Rule Formula

Example validation rule:


AND(
NOT(ISNEW()),
OR(
ISPICKVAL(StageName,"Closed Won"),
ISPICKVAL(StageName,"Closed Lost")
)
)


---

## Explanation

| Function | Purpose |
|--------|--------|
| `NOT(ISNEW())` | Ensures the rule runs only on record update |
| `ISPICKVAL(StageName,"Closed Won")` | Checks if stage is Closed Won |
| `ISPICKVAL(StageName,"Closed Lost")` | Checks if stage is Closed Lost |
| `OR()` | Triggers if either stage is selected |
| `AND()` | Combines all conditions |

Meaning:

If the opportunity **already exists** and its stage is **Closed Won or Closed Lost**, the record **cannot be edited**.

---

# 5. Example Error Message


This opportunity is closed and cannot be edited.
```

This message appears when a user attempts to update the record.

---

# 6. How to Create the Validation Rule

### Step 1

Go to:

```
Setup → Object Manager
```

---

### Step 2

Select:

```
Opportunity
```

---

### Step 3

Click:

```
Validation Rules
```

---

### Step 4

Click:

```
New
```

---

### Step 5

Enter:


Rule Name: Lock_Closed_Opportunity


Add the formula:

```
AND(
NOT(ISNEW()),
OR(
ISPICKVAL(StageName,"Closed Won"),
ISPICKVAL(StageName,"Closed Lost")
)
)
```

---

### Step 6

Add Error Message:

```
Closed opportunities cannot be edited.
```

Choose error location:

```
Top of Page
```

Save.

---

# 7. Optional Enhancement (Allow Admin to Edit)

Sometimes administrators should still be able to edit closed opportunities.

Updated validation rule:

```
AND(
$Profile.Name <> "System Administrator",
OR(
ISPICKVAL(StageName,"Closed Won"),
ISPICKVAL(StageName,"Closed Lost")
)
)
```

Meaning:

- Normal users → record locked
- Admin users → allowed to edit

---

# 8. Quick Summary

| Concept | Explanation |
|------|------|
| Lock Opportunity | Prevent editing after closing |
| Implementation | Validation Rule |
| Condition | Stage = Closed Won or Closed Lost |
| Result | Record cannot be updated |

---

# Interview Tip

A very common Salesforce interview question:

**Q: How do you lock an opportunity once it is closed?**

Answer:

We create a **Validation Rule on the Opportunity object that prevents updates when the Stage is Closed Won or Closed Lost**, ensuring that closed deals cannot be modified.

# View Setup Audit Trail in Salesforce to Track Changes Done in Org by Users

## 1. What is Setup Audit Trail

**Setup Audit Trail** is a Salesforce feature used to **track configuration changes made in the Salesforce setup area**.

It records **who made the change, what was changed, and when the change occurred**.

This helps administrators monitor and audit changes made by users in the organization.

Example tracked changes:

- Creation or modification of fields
- Changes in profiles or permissions
- Validation rule updates
- Workflow or flow changes
- Page layout changes

---

# 2. Why We Use Setup Audit Trail

Setup Audit Trail is used to **maintain transparency and track system changes**.

### Benefits

- Tracks configuration changes
- Helps troubleshoot issues
- Provides accountability
- Supports security and compliance
- Helps identify who made a specific change

---

## Example Scenario

Suppose a validation rule suddenly stops working.

The administrator can check **Setup Audit Trail** to see:

- Who modified the validation rule
- When the change was made
- What exactly was changed

This helps quickly identify the source of the issue.

---

# 3. What Information Setup Audit Trail Shows

The Setup Audit Trail displays several details about changes.

| Field | Description |
|------|-------------|
| Date | When the change was made |
| User | Who made the change |
| Action | What type of action occurred |
| Section | Where the change happened |
| Details | Description of the change |

Example entry:

| Date | User | Action |
|-----|------|------|
| 20 May 2024 | Admin User | Modified Validation Rule |

---

# 4. How Setup Audit Trail Works

```
User makes configuration change
        ↓
Salesforce records the change
        ↓
Entry added to Setup Audit Trail
        ↓
Admin can view the change history
```

This allows administrators to **monitor all setup-level activities**.

---

# 5. How to View Setup Audit Trail (Step-by-Step)

### Step 1

Go to:

```
Setup
```

---

### Step 2

In the Quick Find search box, search for:

```
View Setup Audit Trail
```

---

### Step 3

Click:

```
Setup Audit Trail
```

---

### Step 4

You will see a list of **recent configuration changes** made in the organization.

---

# 6. Download Setup Audit Trail

Salesforce allows administrators to **download the full audit trail**.

Steps:

```
Setup → View Setup Audit Trail → Download
```

The downloaded file contains **up to 180 days of history**.

---

# 7. Limitations

| Limitation | Description |
|-----------|-------------|
| UI Display Limit | Shows the last 20 changes |
| Download Limit | Up to 180 days of history |
| Scope | Tracks only setup/configuration changes |

Note:

It does **not track record-level changes**.

For record changes use:

```
Field History Tracking
```

---

# 8. Setup Audit Trail vs Field History Tracking

| Feature | Setup Audit Trail | Field History Tracking |
|-------|------------------|-----------------------|
Purpose | Tracks setup/configuration changes | Tracks record field changes |
Scope | Org configuration | Record data |
Example | Validation rule update | Opportunity amount change |

---

# 9. Key Points

- Setup Audit Trail tracks **administrative configuration changes**.
- Helps identify **who made changes and when**.
- Shows **recent changes in setup area**.
- Full history can be **downloaded for up to 180 days**.

---

# Interview Tip

Common Salesforce Interview Question:

**Q: What is Setup Audit Trail in Salesforce?**

Answer:

Setup Audit Trail is a feature that **tracks and records configuration changes made in the Salesforce setup area**, showing **who made the change, what was changed, and when the change occurred**.

# Update Specific Fields of Locked Opportunity Through Quick Action (Salesforce)

## 1. What is the Requirement

Sometimes companies **lock opportunities after they are closed** (Closed Won or Closed Lost) to prevent users from modifying important data.

However, the business may still allow users to update **a few specific fields**, such as:

- Description
- Follow-up notes
- Renewal date
- Internal comments

This can be implemented using a **Quick Action along with a Validation Rule**.

The validation rule **locks the record**, while the **Quick Action allows updates to only selected fields**.

---

# 2. Why We Use This Approach

This approach helps maintain **data integrity while still allowing controlled updates**.

### Benefits

- Prevents unauthorized changes
- Keeps important sales data accurate
- Allows controlled updates to specific fields
- Improves process compliance

---

# Example Scenario

Company rule:

> Once an opportunity is **Closed Won**, users should not edit the record.

But users must still update:

- Customer Feedback
- Internal Notes

Solution:

- Lock opportunity using **Validation Rule**
- Allow updates using **Quick Action**

---

# 3. How the Solution Works

```
Opportunity Closed
        ↓
Validation Rule locks record
        ↓
Normal edit is blocked
        ↓
Quick Action allows update of specific fields
        ↓
Record is updated
```

This ensures only **allowed fields can be modified**.

---

# 4. Step 1 — Create Validation Rule to Lock Opportunity

Go to:

```
Setup → Object Manager → Opportunity → Validation Rules
```

Create rule:

```
AND(
NOT($Permission.Edit_Closed_Opportunity),
OR(
ISPICKVAL(StageName,"Closed Won"),
ISPICKVAL(StageName,"Closed Lost")
)
)
```

Error Message:

```
Closed opportunities cannot be edited.
```

This locks the record unless the user has a **special permission**.

---

# 5. Step 2 — Create Quick Action to Update Fields

Go to:

```
Setup → Object Manager → Opportunity
```

Then:

```
Buttons, Links, and Actions → New Action
```

Configuration:

```
Action Type: Update a Record
Label: Update Closed Opportunity
```

Save.

---

# 6. Step 3 — Configure Quick Action Layout

Add only the fields you want users to edit.

Example fields:

```
Customer Feedback
Internal Notes
Follow-up Date
```

Do **NOT add other fields**.

Save.

---

# 7. Step 4 — Add Quick Action to Page Layout

Go to:

```
Opportunity → Page Layouts
```

Edit the layout and add the action under:

```
Salesforce Mobile and Lightning Experience Actions
```

Save.

---

# 8. Step 5 — Create Custom Permission

Go to:

```
Setup → Custom Permissions
```

Create:

```
Edit_Closed_Opportunity
```

---

# 9. Step 6 — Assign Permission via Permission Set

Go to:

```
Setup → Permission Sets
```

Create permission set:

```
Closed Opportunity Editor
```

Add the custom permission:

```
Edit_Closed_Opportunity
```

Assign the permission set to users.

---

# 9. Result

| Action | Result |
|------|------|
Edit opportunity normally | Blocked |
Use quick action | Allowed |
Edit restricted fields | Not allowed |

This ensures **controlled updates only through Quick Action**.

---

# 10. Real Project Example

Closed opportunities must remain locked.

But sales managers can update:

- Renewal Date
- Customer Feedback

Solution:

```
Validation Rule → Lock record
Quick Action → Allow specific field updates
```

---

# 11. Key Points

- Validation rule locks closed opportunities
- Quick action allows editing selected fields
- Quick action uses **Quick Action Layout**
- Custom permissions control access

---

# Interview Tip

**Common Salesforce Interview Question**

Q: How do you allow updating specific fields on a locked opportunity?

Answer:

We lock the opportunity using a **Validation Rule** and create a **Quick Action with a limited layout** that allows users to update only specific fields.



# Set Component Visibility on Record Page in Salesforce Lightning

## 1. What is Component Visibility

**Component Visibility** in Salesforce Lightning allows administrators to **control when a component appears on a record page based on specific conditions**.

This means a component will **only be visible if certain criteria are met**.

These criteria can depend on:

- Record fields
- User profile
- Record type
- Device type
- User permissions

This feature is configured using **Lightning App Builder**.

---

# 2. Why We Use Component Visibility

Component visibility helps create a **dynamic user interface** where users see only the information relevant to them.

### Benefits

- Improves user experience
- Reduces page clutter
- Shows relevant information only
- Supports role-based visibility
- Improves productivity

---

# Example Scenario

Suppose a company wants to show a **Special Discount Component** only when:

```
Opportunity Amount > 100000
```

If the amount is less than that value, the component should **not appear on the record page**.

Component visibility makes this possible.

---

# 3. Where Component Visibility is Used

Component visibility can be applied to components such as:

- Related Record
- Report Chart
- Rich Text
- Visualforce
- Custom Lightning Components
- Standard Lightning Components

These components appear on **Lightning Record Pages**.

---

# 4. How Component Visibility Works

```
User opens record page
        ↓
Salesforce evaluates visibility conditions
        ↓
If condition = TRUE
        ↓
Component is displayed
        ↓
If condition = FALSE
        ↓
Component is hidden
```

This ensures only **relevant components appear** for users.

---

# 5. Types of Visibility Filters

Salesforce allows multiple visibility filters.

| Filter Type | Description |
|-------------|-------------|
Record Field | Show component based on record field value |
User | Show component for specific users |
Profile | Show component for specific profiles |
Permission | Show component if user has certain permission |
Device | Show component only on desktop or mobile |

---

# 6. How to Set Component Visibility (Step-by-Step)

### Step 1

Go to:

```
Setup → Lightning App Builder
```

---

### Step 2

Open an existing **Record Page** or create a new one.

```
Edit Page
```

---

### Step 3

Select the component you want to control.

Example:

```
Rich Text Component
Report Chart
Related Record
```

---

### Step 4

On the right panel, find:

```
Set Component Visibility
```

Click:

```
Add Filter
```

---

### Step 5

Choose filter type.

Example:

```
Record Field
```

---

### Step 6

Configure the condition.

Example:

```
Field: Opportunity Amount
Operator: Greater Than
Value: 100000
```

Save.

---

### Step 7

Click:

```
Save → Activate
```

Now the component will appear **only when the condition is satisfied**.

---

# 7. Example Use Cases

### Example 1 – High Value Opportunity

Show a **Special Discount Component** when:

```
Opportunity Amount > 100000
```

---

### Example 2 – Profile-Based Visibility

Show **Manager Dashboard Component** only for:

```
Profile = Sales Manager
```

---

### Example 3 – Record Type Visibility

Show component when:

```
Record Type = Enterprise Customer
```

---

# 8. Component Visibility vs Page Layout

| Feature | Component Visibility | Page Layout |
|--------|---------------------|-------------|
Purpose | Controls when components appear | Controls field arrangement |
Customization | Dynamic | Static |
Location | Lightning App Builder | Object Manager |

---

# 9. Key Points

- Component visibility makes **Lightning pages dynamic**.
- Components appear only when **specific conditions are met**.
- Configured in **Lightning App Builder**.
- Supports filters like **record fields, profiles, permissions, and device type**.

---

# Interview Tip

**Common Salesforce Interview Question**

Q: What is Component Visibility in Salesforce Lightning?

Answer:

Component Visibility allows administrators to **control when components appear on a Lightning page based on conditions such as record fields, user profiles, or permissions**, creating a dynamic and personalized user interface.

# Related List – Single Component in Salesforce Lightning

## 1. What is Related List – Single

**Related List – Single** is a Lightning component used on a **Record Page** to display records from a **specific related list**.

It shows **only one related list** instead of displaying all related lists together.

This component is configured in **Lightning App Builder**.

Example:

On an **Account record page**, you can display:

- Contacts
- Opportunities
- Cases

But using **Related List – Single**, you can display **only one related list at a time**, such as only **Contacts**.

---

# 2. Why We Use Related List – Single

Related List – Single is used when we want to **highlight a specific related object on the record page**.

### Benefits

- Focus on important related data
- Better page layout organization
- Improves user experience
- Shows only relevant related records
- Allows flexible page design

---

# Example Scenario

Object Relationship:

```
Account (Parent)
   ↓
Contact (Child)
```

Requirement:

Show **Contacts related to the Account** directly on the Account record page.

Using **Related List – Single**, we can display only the **Contact related list**.

---

# 3. How Related List – Single Works

```
User opens Parent Record
        ↓
Salesforce loads Record Page
        ↓
Related List – Single component reads relationship
        ↓
Displays related child records
```

Example:

```
Account Record
      ↓
Contacts (Related List – Single)
      ↓
Shows all contacts linked to that account
```

---

# 4. Difference Between Related Lists and Related List – Single

| Feature | Related Lists | Related List – Single |
|-------|--------------|----------------------|
Displays | All related lists | Only one related list |
Customization | Limited | More control |
Page Layout | Fixed | Flexible placement |

Example:

```
Related Lists component:
Contacts + Opportunities + Cases
```

```
Related List – Single component:
Only Contacts
```

---

# 5. How to Add Related List – Single (Step-by-Step)

### Step 1

Go to:

```
Setup → Lightning App Builder
```

---

### Step 2

Open the **Record Page** for an object.

Example:

```
Account Record Page
```

Click:

```
Edit Page
```

---

### Step 3

From the component panel, drag:

```
Related List – Single
```

onto the page.

---

### Step 4

Configure the component settings.

Example:

```
Related List: Contacts
Parent Record: Account
```

You can also choose:

- Number of records to display
- Fields shown
- Sort order

---

### Step 5

Click:

```
Save → Activate
```

Now the related records will appear on the record page.

---

# 6. Example Use Cases

### Example 1 – Account → Contacts

Display contacts related to the account.

```
Account
   ↓
Contacts (Related List – Single)
```

---

### Example 2 – Opportunity → Products

Display products added to an opportunity.

```
Opportunity
   ↓
Opportunity Products
```

---

### Example 3 – Case → Activities

Display activities related to a case.

```
Case
   ↓
Tasks / Events
```

---

# 7. Key Points

- Related List – Single shows **one related list only**.
- Used on **Lightning Record Pages**.
- Configured in **Lightning App Builder**.
- Helps highlight **important related records**.

---

# Interview Tip

**Common Salesforce Interview Question**

Q: What is the Related List – Single component in Salesforce Lightning?

Answer:

The Related List – Single component displays **one specific related list of a record on the Lightning Record Page**, allowing administrators to highlight important related records separately.


# Salesforce Administration Features

This document explains important Salesforce admin features:

- Default Landing Page
- Enhanced Profile View
- Enable Login Button
- Setup Audit Trail

---

# 1. Default Landing Page

## What is Default Landing Page

The **Default Landing Page** is the page that appears automatically when a user **logs into Salesforce**.

It determines which page users see first after login.

Examples:

- Home Page
- Custom App Page
- Dashboard
- Specific Object Tab

---

## Why We Use Default Landing Page

Setting a default landing page helps improve **user productivity and navigation**.

### Benefits

- Users start work quickly
- Important information appears immediately
- Customized experience for different users
- Reduces navigation steps

---

## Example Scenario

A sales team wants users to see **Opportunities immediately after login**.

Solution:

Set **Opportunities tab as the default landing page**.

Now when users log in:

```
Login → Opportunities Page Opens
```

---

## How to Set Default Landing Page

### Method 1 — Using Profile

1. Go to:

```
Setup → Profiles
```

2. Select the profile.

3. Edit the **Default Landing Tab**.

4. Choose the tab:

Example:

```
Home
Accounts
Opportunities
Dashboard
```

Save.

---

# 2. Enhanced Profile View

## What is Enhanced Profile View

**Enhanced Profile View** provides a **modern and organized interface for managing user profiles**.

It makes it easier for administrators to manage:

- Object permissions
- Field permissions
- System permissions
- Tab visibility
- App settings

---

## Why We Use Enhanced Profile View

Benefits:

- Better user interface
- Easier permission management
- Faster navigation
- Organized layout

---

## Example Scenario

An admin wants to give a profile access to:

```
Read + Create access to Opportunity
```

Using **Enhanced Profile View**, the admin can easily update these permissions.

---

## How to Enable Enhanced Profile View

1. Go to:

```
Setup
```

2. Search for:

```
User Management Settings
```

3. Enable:

```
Enhanced Profile User Interface
```

Save.

---

# 3. Enable Login Button

## What is Enable Login Button

The **Login Button** allows administrators to **log in as another user** without knowing their password.

This feature is used for **troubleshooting and support**.

---

## Why We Use Login Button

Benefits:

- Helps admins troubleshoot user issues
- Allows testing user permissions
- Helps support teams replicate problems

---

## Example Scenario

A user reports:

```
"I cannot see the Opportunity tab."
```

Admin can click:

```
Login → User Account
```

Then check exactly what the user sees.

---

## How to Enable Login Button

### Step 1

Go to:

```
Setup → Login Access Policies
```

---

### Step 2

Enable:

```
Administrators Can Log in as Any User
```

Save.

---

### Step 3

Now go to:

```
Setup → Users
```

Open a user record.

You will see:

```
Login
```

Click it to access the user's account.

---

# 4. Setup Audit Trail

## What is Setup Audit Trail

**Setup Audit Trail** tracks **configuration changes made in Salesforce Setup**.

It records:

- Who made the change
- What change was made
- When the change happened

---

## Why We Use Setup Audit Trail

Benefits:

- Tracks system changes
- Improves transparency
- Helps troubleshoot configuration issues
- Supports compliance and security

---

## Example Scenario

A validation rule suddenly stops working.

Admin checks:

```
Setup Audit Trail
```

To find:

```
Who modified the validation rule
When the change happened
```

---

## What Setup Audit Trail Records

Examples of tracked changes:

- Field creation
- Validation rule updates
- Profile permission changes
- Workflow rule modifications
- Page layout updates

---

## How to View Setup Audit Trail

### Step 1

Go to:

```
Setup
```

---

### Step 2

Search:

```
View Setup Audit Trail
```

---

### Step 3

Open:

```
Setup Audit Trail
```

You will see:

| Date | User | Action | Section |
|-----|-----|------|------|
| 20 May 2024 | Admin | Modified Validation Rule | Opportunity |

---

## Download Audit Trail

Salesforce allows downloading audit logs.

Steps:

```
Setup → Setup Audit Trail → Download
```

Download contains **up to 180 days of history**.

---

# Quick Summary

| Feature | Purpose |
|-------|--------|
| Default Landing Page | Page shown after login |
| Enhanced Profile View | Improved profile permission management |
| Enable Login Button | Admin can log in as another user |
| Setup Audit Trail | Tracks configuration changes in org |

---

# Interview Tip

Common Salesforce Interview Question:

**Q: What is Setup Audit Trail in Salesforce?**

Answer:

Setup Audit Trail tracks **configuration changes made in Salesforce Setup**, showing **who made the change, what was changed, and when the change occurred**.

```