# MedHub User & Course Administration Guide

---

## Adding a New Faculty Member to MedHub

### Pre-Verification
- Verify that the request is from a **Course Director**.
- **Always check FORMS** — never assume a faculty member in GME has a MSE Faculty Appointment.

#### Faculty Appointment Workflow

<details>
``` mermaid
flowchart TD
    A[Start] --> B[Go to One.IU → HRMS]
    B --> C[Click All HRMS eDocs]
    C --> D[Enter University ID]
    D --> E[Click Search]
    E --> F[Open Hire Employee → Route Log]

    F --> G{Is Route Log Approved?}
    G -- Yes, processing --> H[Wait for DB Sync]
    G -- No / Not found --> I{Faculty Visible in MedHub?}

    I -- No --> J[Faculty may exist in GME only]
    J --> K[Request GME to link user to MedHub UME]

    I -- Yes --> L[Continue MedHub Setup]

```
</details>

- If not found in **FORMS**, check **FAPPD**.
- If not found but an **HRMS ID** exists:
  1. Go to **One.IU → HRMS**
  2. Click **All HRMS eDocs**
  3. Scroll to **University ID** and enter the ID
  4. Click **Search**
  5. Open **Hire Employee → Route Log**
  6. If approved but processing, wait for DB sync

### Faculty Exists but Not Visible
- Faculty may exist in **GME** only
- Request that GME link the user back to **MedHub UME**

---

## Create Faculty Record
1. Click **New Faculty Member**  
   *Figure 1 – User Management*
2. Enter:
   - First Name
   - Last Name
   - Start Date
   - Username
   - Full Email Address

### Username Rules
- **IU Email:** portion before `@`
- **Non-IU Email:** portion before `@` + domain

| Email | Username |
|------|---------|
| mrose@mhhcc.org | mrose.mhhcc |
| yabbadabba@doo.edu | yabbadabba |

*Figure 2 – Adding New Faculty*

3. Click **Save**

---

## Verify Auto-Populated Fields (FORMS)

| Field | Source | Notes |
|-----|--------|-------|
| Title | FORMS | Use official appointment title |
| Specialty | FORMS | Must match faculty record |
| Employee ID | FORMS | Required |
| Work Phone | FORMS | Department phone preferred |
| Mail Code | FORMS | Example: IUSM-Indianapolis |
| Work Address | FORMS | Primary campus |

### Staff Type
- Faculty  
- Adjunct Faculty  
- Volunteer Faculty  

Click **Save**

---

## Assign Courses
1. Open **Program Services** tab
2. If already in GME, services may be preloaded
3. Click **Add/Modify Course**
4. Select required course(s)
5. Click **Save**

*Figures 3–4 – Faculty Information*

---

## Post-Setup
- Notify the **Clerkship/Course Coordinator**
- Steps may change as systems integrate
- Faculty **must** have an IUSM appointment

---

## Course / Clerkship-Specific Rules

### Phase 1 Courses
- Contact **Statewide/Regional Clerkship Coordinator**
- Confirm active appointment or true outside faculty
- Check with **Sarah Lang** if unclear
- If eDoc in process → OK to add as *Faculty Educator*
- If no eDoc → **Do not add**

### Clerkships
- Check FORMS for **Active Appointment**
- If eDoc pending → OK to add
- If none → contact Clerkship Coordinator

#### St. Vincent Residents
- Add as **Faculty**
- Must use institutional email (`@stvincent` or `@ascension`)
- Staff Type: *St. Vincent’s Resident/Ball Resident*
- Issued non-HRMS ID

---

## Annual Maintenance
- Annual faculty add list from Course Coordinators
- If already in MedHub:
  - Check IU credential usage
  - **Do not change email** if IU login used
- Inactive for **365 days → auto-inactivated**

---

## Adding Admin Users

### Student Administrator
- Verify request from **MSE Leadership**
- Role: **School Coordinator**

#### Setup
1. Security → Student Coordinators → **+ Add Coordinator**
2. Enter:
   - First Name
   - Last Name
   - Username
   - Email
3. User Type: *School Coordinator*

#### Access Settings

| Category | Access |
|--------|--------|
| Security | Evaluations-Reports |
| Student Demographics | Settings/Lists |
| Evaluations-Viewing | Schedules-Definition |
| Evaluations-Forms | Reports |
| Evaluations-Delivery | — |

*Figure 5 – School Admin Access*

⚠️ **Do NOT assign Security by default**

**Approved Security Users Only**
- Alison Banta
- Joel Smith

---

## Course Coordinator Role
- Follow Student Admin setup steps
- Username format: `usernameadmin` (Dean’s Office only)
- User Type: **Course Coordinator**

### Allowed Access

| Area | Access |
|-----|--------|
| Student Demographics | Schedules-Definition |
| Evaluations-Viewing | Conferences |
| Evaluations-Delivery | Procedures |
| Evaluations-Reports | Reports |

❌ Exclude **Evaluation Forms** (PAE only)

---

## Role Linking (Dean’s Office Only)
1. Student Admin → **User Links**
2. **+ Add User Link**
3. Select two roles
4. Submit

Allows user to switch roles

---

## Coordinator Types

### Statewide Coordinator
- Sets up services for all campuses
- Must be **Primary Coordinator** for all courses
- Ensure **Schedules-Definition** enabled

### Regional Coordinator Restrictions
Remove:
- Evaluations-Viewing
- Evaluations-Reports
- Evaluations-Forms
- Schedules-Definition
- Settings/Lists

---

## Default Access
- Faculty & Students: **Automatic**
- Exception: Course/Clerkship Director

### Registrar
- Student Admin + Course Admin
- Select assigned courses

### PAE Staff
- **Dan Trujillo & Anthony Masseria:** Student + Course Admin
- Others: Course Admin only

### CAITS Staff (Course Admin Only)
Provide:
- Student Demographics
- Evaluations-Viewing
- Evaluations-Reports
- Conferences
- Procedures
- Reports

Do NOT provide:
- Settings/Lists
- Evaluations-Forms
- Evaluations-Delivery
- Schedules-Definition

### BI Staff
- Course Admin (all programs)
- Evaluation access limited to select users

---

## Non-Standard MedHub Access
- Complete **MedHub Request for Access Form**
- Complete required tutorials and policy acknowledgements
- Submit via **MedHub Help Ticket**
- Admin verifies IU compliance
- Store completed form in BOX
- Print copy sent to **Joel Smith** (temporary)

---

## Adding Sites
1. Login as **Student Admin**
2. Site Management → **Site List**
3. Verify site does not already exist
4. Confirm **Affiliation Agreement** on file
5. Click **+ Add New Site**

### Site Details
- Site Name
- Short Name
- Abbreviation (unique)
- Site Type:
  - Offsite – Affiliated
  - Internal – IUSM
  - Offsite – Non-Affiliated

6. Enter Site Address → **Submit**
7. Add Contract/Agreement with expiration date

---

## Procedures (RCEs)

### Procedure Form Settings

| Setting | Value | Notes |
|-------|-------|------|
| Supervisor Menu | Only Faculty in Course | — |
| Include Residents | Yes | — |
| Visit Types | No | FM exception |
| Case Summary | No | Comment field exists |
| Clinics in Location | No | IM/FM optional |
| Patient Info | No | — |

### Procedure Types
- Maximum per form: **1**
- Force one procedure: ✅
- Allow “Other”: ✅
- Roles: Performed / Assisted / Observed

### Verification
- Student-initiated evals: ❌
- Enable Verification: ✅

---

## Course Setup

### Create Course
- Site Management → **Add New Course**
- Enter name, code, campus, class years

### Link Evaluations
- Evaluations → Manage Evaluation Forms
- Update Course List → **Read-Only**

### RCE Setup Options
1. Copy from another course
2. Add procedure manually
3. Import via template
