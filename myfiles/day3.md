# Sales vs Sales Console Apps in Salesforce Lightning

In Salesforce Lightning, both **Sales App** and **Sales Console App** are used by sales teams, but their **navigation style and productivity features** are different. The main difference is how users **open and manage records** while working.

---

# 1. Sales App (Standard Navigation)

The **Sales App** uses **standard navigation** and provides a simple interface.

## Key Features
- Single record view at a time
- Easy navigation between objects (Accounts, Leads, Opportunities)
- Clean and simple interface
- Best for users who work on **one record at a time**

## How it Works
Example workflow:

1. Open **Account**
2. Click related **Contact**
3. Contact opens in a **new page**
4. Previous record closes

## Use Cases
- Small sales teams
- Beginners in Salesforce
- When multitasking is not required

## Example Tabs
- Home
- Leads
- Accounts
- Contacts
- Opportunities
- Reports

---

# 2. Sales Console App (Console Navigation)

The **Sales Console App** is designed for **high productivity and multitasking**.

## Key Features
- Multiple **tabs and subtabs**
- View several records **on the same screen**
- **Split view** for list and record
- Faster switching between records
- Tabs stay open even after navigation

## How it Works
Example workflow:

1. Open **Account** → Opens as **Primary Tab**
2. Click **Contact** → Opens as **Subtab under Account**
3. Click **Opportunity** → Opens as another **Subtab**

Users can quickly switch between them.

## Use Cases
- Large sales teams
- Inside sales teams
- Call centers
- When working with multiple records simultaneously

---

# Quick Comparison

| Feature | Sales App | Sales Console App |
|--------|-----------|------------------|
| Navigation | Standard Navigation | Console Navigation |
| Records Open | One record at a time | Multiple tabs/subtabs |
| Productivity | Normal | High productivity |
| UI | Simple | Advanced workspace |
| Best For | Beginners | Multitasking sales teams |

---

# Simple Way to Remember

**Sales App → Simple navigation**

**Sales Console → Multi-tab workspace**

---

# Real Life Example

If a salesperson is calling customers:

- **Sales App:** Open customer → close → open next customer
- **Sales Console:** Open many customers in **tabs** and switch quickly without losing context.


# Service vs Service Console Apps in Salesforce Lightning

In Salesforce Lightning, both **Service App** and **Service Console App** are used by **customer support teams** to manage cases and customer interactions.

The main difference is **how users navigate and handle multiple records while working**.

---

# 1. Service App (Standard Navigation)

The **Service App** uses **standard navigation**, where users work on **one record at a time**.

It is simple and easy to use, making it suitable for smaller support teams or users who do not need to manage many cases simultaneously.

## Key Features

- Standard navigation interface
- One record open at a time
- Simple and clean UI
- Easy switching between objects

## Example Tabs

- Home
- Cases
- Accounts
- Contacts
- Knowledge
- Reports

## How it Works

Example workflow:

1. Open a **Case**
2. Click related **Contact**
3. Contact record opens in a **new page**
4. Previous record closes

This means the user cannot easily work on multiple records at the same time.

## Best Use Cases

- Small support teams
- Simple case management
- Users who handle fewer cases
- Beginners learning Salesforce

---

# 2. Service Console App (Console Navigation)

The **Service Console App** is designed for **high productivity support teams** who manage many customer cases.

It uses **console navigation**, which allows multiple records to be open at the same time using **workspace tabs and subtabs**.

This helps agents quickly switch between cases, contacts, and accounts.

## Key Features

- Workspace tabs
- Subtabs for related records
- Multiple records open simultaneously
- Faster navigation
- Split view for case lists
- Better productivity for support agents

## Example Tabs

- Cases
- Accounts
- Contacts
- Knowledge
- Reports
- Dashboards

## How it Works

Example workflow:

1. Open **Case** → Opens as a **Primary Tab**
2. Click **Contact** → Opens as a **Subtab**
3. Click **Account** → Opens as another **Subtab**

All related records remain open, allowing agents to switch between them quickly.

## Best Use Cases

- Large customer support teams
- Call centers
- Help desks
- High case volume environments

---

# Quick Comparison

| Feature | Service App | Service Console App |
|-------|------|------|
| Navigation | Standard Navigation | Console Navigation |
| Records Open | One at a time | Multiple tabs and subtabs |
| Productivity | Normal | High productivity |
| Interface | Simple | Advanced workspace |
| Best For | Small teams | Large support teams |

---

# Simple Way to Remember

**Service App → Simple navigation**

**Service Console → Multi-tab workspace for support agents**

---

# Real-Life Example

Suppose a support agent is handling customer issues.

### Service App

Agent workflow:

Open Case → Close → Open next Case

Only one case is visible at a time.

### Service Console

Agent workflow:

Open multiple cases in **tabs**

Switch quickly between:

- Case
- Contact
- Account
- Knowledge articles

This improves efficiency and reduces time spent navigating.

---

# Important Tip

Most organizations with **large support teams use Service Console** because it allows agents to **handle multiple cases simultaneously**, improving customer support efficiency.


# Validation Rules in Salesforce

A **Validation Rule** is used to ensure that data entered into Salesforce meets specific conditions before a record is saved.

If the validation rule condition evaluates to **TRUE**, Salesforce **prevents the record from being saved** and shows an **error message**.

Validation rules help maintain **data quality and consistency**.

---

# Default Behavior of Validation Rules

By default, a **validation rule runs on both:**

- Record **creation**
- Record **update**

This means whenever a user:

1. Creates a new record
2. Edits an existing record

Salesforce evaluates the validation rule.

If the rule condition becomes **TRUE**, the record **cannot be saved**.

### Example

Validation Rule:

```
AND(
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

Meaning:

If **Opportunity Stage = Closed Won** and **Amount is blank**, the record cannot be saved.

This rule will work:

- When creating a new opportunity
- When updating an existing opportunity

---

# Validation Rule Only on Record Creation

Sometimes we want a validation rule to run **only when a record is created**.

Salesforce provides the function:

```
ISNEW()
```

### Purpose

`ISNEW()` returns:

- **TRUE** when the record is **being created**
- **FALSE** when the record is **being updated**

### Example

```
AND(
ISNEW(),
ISBLANK(Phone)
)
```

Meaning:

When a **new record is created**, the **Phone field must not be blank**.

If someone creates a record without phone → **error appears**.

But if someone edits the record later → the rule will **not trigger**.

---

# Validation Rule Only on Record Update

If we want the rule to run **only when a record is updated**, we use:

```
NOT(ISNEW())
```

### Example

```
AND(
NOT(ISNEW()),
ISBLANK(Email)
)
```

Meaning:

When updating an existing record, the **Email field must not be blank**.

This rule **does not run during record creation**.

---

# Detecting Field Changes During Update

Sometimes we want validation to run **only when a specific field changes**.

For this, Salesforce provides:

```
ISCHANGED(FieldName)
```

### Example

```
AND(
ISCHANGED(StageName),
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

Meaning:

If someone **changes Opportunity Stage to Closed Won**, then **Amount must be filled**.

---

# Important Functions Used in Validation Rules

| Function | Purpose |
|------|------|
| ISNEW() | Checks if the record is being created |
| NOT(ISNEW()) | Checks if the record is being updated |
| ISCHANGED() | Detects if a field value changed |
| PRIORVALUE() | Returns the previous value of a field |

---

# Quick Summary

| Scenario | Formula |
|------|------|
| Run on create and update (default) | No special function |
| Run only on create | `ISNEW()` |
| Run only on update | `NOT(ISNEW())` |
| Run when a field changes | `ISCHANGED(Field)` |

---

# Example Scenario

Suppose a company requires:

- Phone number **only during account creation**

Validation Rule:

```
AND(
ISNEW(),
ISBLANK(Phone)
)
```

Result:

| Action | Result |
|------|------|
| Create record without phone | Error |
| Update record without phone | Allowed |

---

# Key Interview Point

**By default, validation rules run on both record creation and record update unless controlled using functions like `ISNEW()` or `ISCHANGED()`.**


# Profile Check in Salesforce Validation Rules

Sometimes we want a **validation rule to apply only to specific users**.  
In Salesforce, users have **Profiles**, and we can use the **Profile name** inside validation rules to control which users the rule applies to.

This is called a **Profile Check in Validation Rules**.

---

# Why We Use Profile Check

Profile checks are used when **different users have different permissions or responsibilities**.

Some users may need **stricter validation**, while others (like administrators) may need to **bypass the validation rule**.

## Common Use Cases

1. Allow **Admins to bypass validation rules**
2. Apply validation **only to Sales users**
3. Prevent **Support users from editing certain fields**
4. Restrict specific actions for **standard users**

Example scenario:

Sales reps should **not close an opportunity without filling the Amount field**,  
but **System Admins should be allowed** to bypass this rule.

---

# How to Apply Profile Check in Validation Rule

Salesforce provides the global variable:

```
$Profile.Name
```

This variable returns the **profile name of the logged-in user**.

We can use it inside the validation rule formula.

---

# Example 1 – Skip Validation for System Administrator

Validation rule:

```
AND(
$Profile.Name <> "System Administrator",
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

### Explanation

Condition becomes TRUE when:

- User profile is **not System Administrator**
- Opportunity stage is **Closed Won**
- Amount field is **blank**

Result:

| User Profile | Result |
|--------------|--------|
| Sales User | Validation error |
| System Administrator | Allowed |

---

# Example 2 – Apply Rule Only for Sales Profile

Validation rule:

```
AND(
$Profile.Name = "Sales User",
ISBLANK(Phone)
)
```

Meaning:

If the user profile is **Sales User**, the **Phone field must not be blank**.

Other profiles are not affected.

---

# Alternative Method (Recommended in Large Orgs)

Instead of checking profile names, some organizations create a **custom permission** and use it in validation rules.

Example:

```
$Permission.Skip_Validation = FALSE
```

This is more flexible because:

- Profiles may change
- Custom permissions are easier to manage

---

# Key Points

- `$Profile.Name` returns the **current user's profile name**
- Used to **apply or skip validation rules for certain users**
- Helps implement **role-based restrictions**

---

# Quick Summary

| Component | Purpose |
|-----------|--------|
| `$Profile.Name` | Returns the logged-in user's profile |
| `=` | Apply rule for specific profile |
| `<>` | Exclude profile from validation |

---

# Interview Tip

A very common pattern in Salesforce is:

```
$Profile.Name <> "System Administrator"
```

This allows **admins to bypass validation rules while restricting other users**.

# Permission Set Check in Validation Rules (Salesforce)

Sometimes we want a **validation rule to apply only to certain users**, while allowing other users to **bypass the rule**.

Instead of checking **Profiles**, Salesforce best practice is to use **Custom Permissions assigned through Permission Sets**.

This approach makes validation rules **more flexible and easier to manage**.

---

# 1. What is Permission Set Check in Validation Rules

A **Permission Set Check** means the validation rule will first check whether the logged-in user has a **specific permission**.

If the user **has the permission**, the validation rule **will be bypassed**.

If the user **does not have the permission**, the validation rule **will execute normally**.

Example logic:

```
If user has bypass permission → allow save
If user does not have permission → run validation rule
```

This allows administrators to **exclude specific users from validation rules**.

---

# 2. Why We Use Permission Sets Instead of Profile Checks

Earlier, admins used **profile checks** in validation rules.

Example:

```
$Profile.Name <> "System Administrator"
```

This approach has several problems.

### Problems with Profile Checks

1. Profile names may change
2. Users may need temporary access
3. Difficult to manage in large organizations
4. Profiles are less flexible

---

### Advantages of Permission Sets

| Feature | Profile Check | Permission Set |
|-------|-------|-------|
| Flexible | ❌ No | ✅ Yes |
| Easy to manage | ❌ No | ✅ Yes |
| Temporary access possible | ❌ No | ✅ Yes |
| Scalable for large organizations | ❌ No | ✅ Yes |

Because of these advantages, **Salesforce recommends using Permission Sets with Custom Permissions**.

---

# 3. Real World Example

Suppose a company rule:

> Opportunity cannot be **Closed Won without Amount**.

But **Sales Managers should bypass this rule**.

Instead of checking their profile, we create a **custom permission**.

Example permission:

```
Bypass_Opportunity_Validation
```

Users with this permission can **skip the validation rule**.

---

# 4. Example Validation Rule Without Permission Check

```
AND(
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

Meaning:

If:

- Stage = Closed Won
- Amount is blank

Then the record **cannot be saved**.

This rule applies to **all users**.

---

# 5. Validation Rule With Permission Check

```
AND(
NOT($Permission.Bypass_Opportunity_Validation),
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

### Explanation

The rule will run only when:

- User **does not have the permission**
- Stage = Closed Won
- Amount is blank

If the user **has the permission**, the validation rule **will not run**.

---

# 6. Implementation Steps

## Step 1 – Create Custom Permission

Go to:

```
Setup → Custom Permissions
```

Click **New**

Example:

```
Label: Bypass Opportunity Validation
Name: Bypass_Opportunity_Validation
```

Save.

---

## Step 2 – Create Permission Set

Go to:

```
Setup → Permission Sets
```

Click **New**

Example:

```
Permission Set Name: Opportunity Manager Access
```

---

## Step 3 – Add Custom Permission to Permission Set

Open the permission set and go to:

```
Custom Permissions → Edit
```

Add:

```
Bypass_Opportunity_Validation
```

Save.

---

## Step 4 – Assign Permission Set to Users

Go to:

```
Permission Set → Manage Assignments
```

Add users such as:

- Sales Manager
- Administrator
- Special users

Save.

---

## Step 5 – Use Permission in Validation Rule

Add the permission check in your validation rule:

```
AND(
NOT($Permission.Bypass_Opportunity_Validation),
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

---

# 7. Result

| User | Has Permission | Validation Rule |
|----|----|----|
| Sales Rep | ❌ No | Rule applies |
| Sales Manager | ✅ Yes | Rule bypassed |
| Admin | ✅ Yes | Rule bypassed |

---

# 8. Syntax Used

To check custom permission in validation rule:

```
$Permission.Permission_API_Name
```

Example:

```
$Permission.Bypass_Opportunity_Validation
```

---

# 9. Key Interview Point

Instead of using **profile checks**, Salesforce best practice is to **create a custom permission and reference it in validation rules using `$Permission.PermissionName`**.

This allows **flexible control over which users can bypass the validation rule**.

# Salesforce Validation Rule Concepts

This document explains important functions used in **Salesforce Validation Rules** with examples.

Validation rules help ensure **data quality and correct data entry** by preventing users from saving records when certain conditions are not met.

---

# 1. Validation Rule

A **Validation Rule** ensures that data entered into Salesforce meets specific conditions before saving the record.

If the formula evaluates to **TRUE**, Salesforce **stops the record from saving** and shows an **error message**.

## Example

Rule:

```
ISBLANK(Phone)
```

Meaning:

If the **Phone field is blank**, the record **cannot be saved**.

Error Message Example:

```
Phone number is required.
```

---

# 2. ISBLANK()

The `ISBLANK()` function checks whether a field is **empty or contains no value**.

## Syntax

```
ISBLANK(FieldName)
```

Returns:

- **TRUE** → Field is empty
- **FALSE** → Field contains a value

## Example

```
ISBLANK(Email)
```

Meaning:

If the **Email field is blank**, the validation rule triggers.

### Practical Scenario

A company requires every **Contact to have an Email**.

Validation Rule:

```
ISBLANK(Email)
```

Error Message:

```
Email is required.
```

---

# 3. AND() Function

The `AND()` function checks whether **multiple conditions are TRUE at the same time**.

The validation rule triggers only if **all conditions are TRUE**.

## Syntax

```
AND(condition1, condition2, condition3)
```

## Example

```
AND(
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

Meaning:

If:

- Opportunity Stage = **Closed Won**
- Amount field is **blank**

Then the record **cannot be saved**.

---

# 4. OR() Function

The `OR()` function checks if **at least one condition is TRUE**.

The validation rule triggers when **any condition becomes TRUE**.

## Syntax

```
OR(condition1, condition2)
```

## Example

```
OR(
ISBLANK(Phone),
ISBLANK(Email)
)
```

Meaning:

If **Phone OR Email is blank**, the validation rule triggers.

Error Message:

```
Phone or Email must be filled.
```

---

# 5. NOT() Function

The `NOT()` function **reverses a logical condition**.

If the condition is **TRUE**, `NOT()` makes it **FALSE**.

If the condition is **FALSE**, `NOT()` makes it **TRUE**.

## Syntax

```
NOT(condition)
```

## Example

```
NOT(ISPICKVAL(StageName,"Prospecting"))
```

Meaning:

The rule triggers if the stage is **not Prospecting**.

### Example Scenario

Only allow editing when the stage is **Prospecting**.

---

# 6. Picklist Check

Picklist values must be checked using the function:

```
ISPICKVAL()
```

## Syntax

```
ISPICKVAL(FieldName,"Value")
```

## Example

```
ISPICKVAL(StageName,"Closed Won")
```

Meaning:

Checks whether **Opportunity Stage = Closed Won**.

### Practical Example

```
AND(
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount)
)
```

Meaning:

When stage becomes **Closed Won**, the **Amount field must not be blank**.

---

# 7. IF() Condition

The `IF()` function performs **conditional logic**.

It returns different results depending on whether a condition is **TRUE or FALSE**.

## Syntax

```
IF(condition, value_if_true, value_if_false)
```

## Example

```
IF(
ISBLANK(Phone),
TRUE,
FALSE
)
```

Meaning:

If phone is blank → return TRUE.

Since validation rules trigger when **TRUE**, the rule will block saving.

### Practical Example

```
IF(
ISPICKVAL(StageName,"Closed Won"),
ISBLANK(Amount),
FALSE
)
```

Meaning:

If stage is Closed Won → check whether Amount is blank.

---

# 8. ISNEW()

The `ISNEW()` function checks whether a record is **being created**.

## Returns

- **TRUE** → Record is being created
- **FALSE** → Record is being updated

## Syntax

```
ISNEW()
```

---

## Example

```
AND(
ISNEW(),
ISBLANK(Phone)
)
```

Meaning:

When creating a new record, **Phone must not be blank**.

If the record is **updated later**, the rule will not trigger.

---

# Example Scenario

Requirement:

Phone number is required **only during record creation**.

Validation Rule:

```
AND(
ISNEW(),
ISBLANK(Phone)
)
```

Result:

| Action | Result |
|------|------|
Create record without phone | Error |
Update record without phone | Allowed |

---

# Quick Summary Table

| Function | Purpose |
|------|------|
| ISBLANK() | Checks if a field is empty |
| AND() | All conditions must be TRUE |
| OR() | Any condition must be TRUE |
| NOT() | Reverses a condition |
| ISPICKVAL() | Checks picklist values |
| IF() | Conditional logic |
| ISNEW() | Checks if record is being created |

---

# Important Interview Tip

Validation rules trigger when the **formula evaluates to TRUE**.

Therefore, formulas are usually written in a way that **TRUE means an error condition**.


