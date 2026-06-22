# Salesforce Admin Learning Roadmap (Learn + Practice)

Goal: Become comfortable with Salesforce Admin concepts by learning and implementing each topic in a Salesforce Developer Org or Trailhead Playground.

Daily Study Plan
- 30% Learning
- 70% Practice in Salesforce

---

# Phase 1: Salesforce Fundamentals

## Goal
Understand what Salesforce is and how CRM systems work.

## Topics
- What is CRM
- What is Salesforce
- Salesforce Clouds (Sales Cloud, Service Cloud)
- Standard Objects
  - Lead
  - Account
  - Contact
  - Opportunity
- Salesforce Editions

## Practice
1. Explore standard objects in Salesforce.
2. Create sample records:
   - 5 Leads
   - Convert Lead to Account + Contact.
3. Observe how Opportunity is created.

## Next Learn
Salesforce UI and Apps.

---

# Phase 2: Salesforce Interface & Apps

## Goal
Understand how Salesforce UI works.

## Topics
- Salesforce Lightning Interface
- Apps in Salesforce
- Navigation Bar
- Object Manager
- Setup Menu

## Practice
1. Create a **Custom App**
2. Add standard objects to the app
3. Change app navigation
4. Customize app logo

## Mini Project
Create a **Student Management App**

## Next Learn
Data Modeling (Objects and Fields)

---

# Phase 3: Data Modeling (Core Salesforce Concept)

## Goal
Understand how data is structured.

## Topics
- Standard vs Custom Objects
- Custom Fields
- Field Data Types
- Schema Builder
- Field Dependencies

## Practice
Create these objects:

Student
Course
Instructor

Add fields like:
- Student Name
- Course Name
- Duration
- Fees

## Exercise
Create 10 records in each object.

## Next Learn
Object Relationships.

---

# Phase 4: Object Relationships

## Goal
Understand how objects connect with each other.

## Topics
- Lookup Relationship
- Master-Detail Relationship
- Junction Object

## Practice

Create relationships:

Student → Course (Lookup)

Course → Instructor (Lookup)

Advanced Practice:
Create a **Junction Object**

Example:
Student_Course_Enrollment

Fields:
- Student
- Course
- Enrollment Date

## Next Learn
Page Customization.

---

# Phase 5: Page Customization

## Goal
Customize how records appear.

## Topics
- Page Layout
- Lightning Record Pages
- Compact Layout
- Record Types
- Business Processes

## Practice

1. Modify page layout.
2. Add sections.
3. Add related lists.
4. Create 2 record types.

Example:
Course Type:
- Online
- Offline

## Next Learn
Security Model.

---

# Phase 6: Security Model (Very Important)

## Goal
Control who can access what data.

## Topics
- Profiles
- Roles
- Permission Sets
- Field Level Security
- Org Wide Defaults
- Sharing Rules

## Practice

1. Create two users:
   - Admin
   - Sales User

2. Restrict access using:
   - Profile
   - Permission Set

3. Test record visibility.

## Next Learn
Data Management.

---

# Phase 7: Data Management

## Goal
Learn how to import and export data.

## Topics
- Data Import Wizard
- Data Loader
- Insert
- Update
- Upsert
- Export

## Practice

1. Create a CSV file with 50 records.
2. Import records into Student object.
3. Update records using Data Loader.

## Next Learn
Automation.

---

# Phase 8: Automation

## Goal
Automate business processes.

## Topics
- Workflow Rules
- Process Builder
- Flow Builder (Most Important)

## Practice

Create automation:

1. When Student record created → send email.
2. When Course fee > 5000 → show warning.
3. Auto create task when enrollment happens.

## Next Learn
Reports and Dashboards.

---

# Phase 9: Reports & Dashboards

## Goal
Generate business insights.

## Topics
- Report Types
- Tabular Reports
- Summary Reports
- Matrix Reports
- Dashboards

## Practice

Create reports:

1. Students per course
2. Courses with highest enrollment
3. Monthly enrollment report

Create dashboard with 4 components.

## Next Learn
AppExchange.

---

# Phase 10: AppExchange

## Goal
Install third-party apps.

## Topics
- What is AppExchange
- Install apps
- Manage packages

## Practice

Install:
- A free reporting app
- A productivity app

## Next Learn
Deployment.

---

# Phase 11: Deployment

## Goal
Move configuration between orgs.

## Topics
- Sandbox
- Change Sets
- Deployment

## Practice

1. Create a sandbox.
2. Deploy object changes via change sets.

---

# Final Project (Important)

Create a **Complete CRM System**

Objects:
- Customer
- Product
- Order
- Payment

Implement:
- Relationships
- Automation
- Security
- Reports
- Dashboard

---

# Certification Preparation

Start preparing for:

Salesforce Certified Administrator

Focus on:
- Security
- Automation
- Data Modeling
- Reports

---

# Daily Progress Tracker

| Day | Topic | Practiced |
|----|------|------|
| Day 1 | Salesforce Basics | ✔ |
| Day 2 | Apps | ✔ |
| Day 3 | Objects | ✔ |
