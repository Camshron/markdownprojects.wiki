## Basic Setup


### Adding New Faculty to MedHub.
```mermaid
flowchart TD
    A[Faculty Request Received] --> B{Request from Course Director?}
    B -- No --> X[Do Not Proceed]
    B -- Yes --> C{Faculty in FORMS?}

    C -- Yes --> D[Proceed to Add Faculty in MedHub]
    C -- No --> E{Faculty in FAPPD?}

    E -- Yes --> D
    E -- No --> F{HRMS ID Exists?}

    F -- No --> Y[Wait for HRMS Record Creation]
    F -- Yes --> G[Check HRMS Hire Status]

    G --> H{Visible in MedHub?}
    H -- Yes --> D
    H -- No --> I[Request GME Link to MedHub UME]




```
### Add a new Faculty Member to MedHub

1. Verify that the request is from a Course Director.
2. Verify that Faculty Member is in **FORMS** 

    - Always check **FORMS**, it is never same to assume that a faculty member in GME has a MSE Faculty Appointment. 

3. If faculty is not in the FORMS database they may be available in the FAPPD database.
4. If they are not available in either database but have been assigned an HRMS ID. You can look them up on HRMS on One.IU.

    - Click on **ALL HRMS eDocs**
    - Scroll down to the entry that says **University ID**, then enter the individuals University ID.
    - Click **Search**
    - At the bottom look at the document that says **Hire Employee**
    - To the right of the HIRE EMPLOYEE document click **Route Log**.
    - If the route log looks similar to the image below that it is essentially approved but waiting to be processed before showing up in the DBs

5. Is the User already in the system but not visible?

    - If faculty is already in the system but not visible, they maybe in GME.
    - Request that GME link user back to MedHub UME.

6. Click **New Faculty Member**

Figure 1-User Management

7. Enter 
    - first 
    - last name
    - start date
    - Username
    - full email address
        - If a faculty member is using non-IU credentials the username should be the following: portion before the @ sign + domain name.
        - This will prevent potential conflicts with the username for faculty using IU credentials where the username will always be the portion before the @ sign.

---
>**Example:** Email is [mrose@mhhcc.org](mailto:mrose@mhhcc.org) 
      Username is mrose.mhhcc
---

---   
>**Example:** Email is [yabbadabba@doo.edu](mailto:yabbadabba@doo.edu)
     Username is yabbadabba
---     
Figure 2-Adding New Faculty

8. After clicking **Save**, verify the following fields are populated from **FORMS**:

| Field        | Source | Notes                              |
|-------------|--------|------------------------------------|
| Title       | FORMS  | Use official appointment title     |
| Specialty   | FORMS  | Must match faculty record          |
| Employee ID | FORMS  | Required for system linkage        |
| Work Phone  | FORMS  | Department phone preferred         |
| Mail Code   | FORMS  | Example: IUSM-Indianapolis         |
| Work Address| FORMS  | Use primary campus address         |

9. Staff Type field: 
    - Faculty
    - Adjunct Faculty
    - Volunteer Faculty

10. Click **Save**
11. Click **Program Services Tab**
    
    - If they are already in the system on the GME side, Services will likely already be loaded.

12. Click **Add/Modify Course**
13. Click the Course(s) they need to be added to
14. Click **Save**

Figure 3-Faculty Information pt. 1

Figure 4-Faculty Information pt.2

15. Once you add the new faculty member be sure to notify the clerkship/course coordinator that the faculty member has been added.
16. The steps above may become obsolete in the future as we integrate more systems with MedHub.
17. Faculty must have an appointment with Indiana University School of Medicine.  T

#### Course/Clerkship Specific Setup

##### Phase 1 courses

1. Contact Statewide/Regional Clerkship Coordinator to communicate the need for the faculty to have an active appointment with the IUSM; or confirm that they are truly an outside faculty member.   ** Please check with Sarah Lang to see who this should be**
2. Check FORMS for an appointment if no appointment Check OFAPD to see if eDoc is in process
3. If the edoc for the faculty appointment is in process, it is OK to set them up as a Faculty Educator
4. If the edoc is not in process, the faculty member should not be set up as faculty
5. Annually you will receive a list of new faculty from the Course Coordinators to Add to MedHub.  

    - If a faculty member is already in MedHub take the appropriate steps to determine whether or not at person has accessed MedHub using their IU credentials.  
    - If they have accessed MedHub via IU credentials do not change their email address to reflect the other email address that the Course Coordinator has given you.
    - Course Coordinators should be checking to ensure they give you the correct email address.

##### Clerkships

1. Check FORMS database for **Active** faculty appointments.  Can check OFAPD to see if eDoc is in the process of getting approved then add the user.
2. If no appointment found or **Inactive** Contact Clerkship Coordinator with the need to complete the edoc to get faculty set up with an appointment with the IUSM.


---
> **Notes**:
>St. Vincent Residents are to be added to the system as faculty.  They must have an institutional email address such as @stvincent or@ascension

> Set Staff Type as “St. Vincent’s Resident/Ball Resident”

>Residents added as faculty will be issued an ID that is not HRMS.

>IUSM Policy: If a faculty member has not been active in MedHub for 365 days, their account will be inactivated.
---

---

### Adding Admin User-Student Administrator

1. Request verification of Addition from MSE leadership
2. Set up **School Coordinator** role.

    - Click **Student Coordinators** under Security heading.
    - Scroll down and click **+ Add Coordinator**. 
 
3. Enter 
    - first
    - last
    - username
    - email address

4. User Type: **School Coordinator**
5. Select all of the following settings:

|        |    |
|--------|----|
|Security| Evaluations-Reports|
|Student Demographics| Settings/Lists|
|Evaluations-Viewing| Schedules-Definition|
|Evaluations-Form| Reports|
|Evaluations-Delivery||

Figure 5-School Admin Access

6. Do not give a Student Admin user the **Security** setting by default.  This setting should only be given to a user that has the designated responsibility of making changes/adding users to the MedHub system.  Refer to the MedHub Manager to determine whom should have Security level access. IUSM MedHub Tech Support may also be able to assist in identifying users that should have security level access.
7. In the near future it may be determined that the number of users with Settings/Lists access may also need to be limited to a few users.
The following users are the only ones that should have the SECURITY setting currently.

   
    - Alison Banta
    - Joel Smith
---

### Adding Course Coordinator Role

1. Follow the steps starting in part II B through B.3.  
2. Make the users username **username** plus the word Admin (usernameadmin).
---
> **Note:** This step is only necessary when giving a Deans Office Level user access.  Otherwise skip to step 4.
---
3. Select **Course Coordinator** as the user type this time.
4. Click **select all** or individual courses.
5. For Course Coordinator access **select all** except for **Evaluation Forms**

---
> **Note:** Only PAE is responsible for evaluation forms.
---
|||
|-|-|
|Student Demographics| Schedules-Definition|
|Evaluations Viewing| Conferences|
|Evaluations-Delivery| Procedures|
|Evaluations-Reports| Reports|

6. Phase 1 Course Admin Access(PAE)

|||
|-|-|
|Student Demographics| Evaluations-Reports|
|Evaluations-Forms| Schedules-Definition|
|Evaluations-Delivery| Reports|

---

### Join the Roles - Student/Course Admins

---
>**Note:** This step is only for a Dean's Office Admin who needs to be a Course Admin as well. 
---

1. As a Student admin click the option **User Links** under the Security Heading
2. If creating a new user link scroll all the way to the bottom and click **+ Add User Link**
3. Select the two roles that you want to link then do a name search from either the pull down menu or name search tool
4. Click **Submit**
5. Select the name of the individual for each role then click **add user link.**
6. Now the user will be able to switch back and forth between roles.

### Statewide Coordinator vs. Regional Coordinator Setup

The Statewide Clerkship Coordinator is responsible for setting up all services for the clerkship within MedHub.
Course Coordinators will not have access to add services to the clerkship.

Follow the procedures below to configure access in MedHub:

#### Statewide Course Coordinator

Responsibilities: Set up MedHub services for all campuses/courses.

Configuration Steps:

1. Specify the **Statewide Coordinator** as the **Primary Coordinator** for each of the nine courses (campuses).

2. Assign the **Course Admin Role:**

    - Within each of the nine courses, ensure that **Schedules-Definition** is checked.

Figure 8 – Statewide Course Coordinator Access

#### Regional Course Coordinator

Access Restrictions:
To limit Regional Course Coordinators:

1. Evaluations:

    - Remove **Evaluations – Viewing and Evaluations – Reports** to prevent access to Individual Faculty Evaluations.

    - Remove **Evaluations – Forms** so they cannot create evaluation forms (handled by PAE).

2. Schedules:
    
    - Remove **Schedules-Definitions** to prevent schedule management (service and session management will be handled by the Statewide Clerkship Coordinator).

3. Settings/Curriculum:
    
    - Remove **Settings/List** to prevent changes to Course Settings and Curriculum.

---
> **Note:** See below for **Regional Course Coordinator Settings**.
---

### Access for Students and Faculty

1. Faculty and Student access is automatic(predetermined set up by MedHub). You will not need to give them any additional access
2. The exception to this is when a faculty member is also the Clerkship/Course Director.
    - To add an individual as a Course Clerkship director you will need to go to the course list, select the course and then add them on the Course information screen.

---

### Access for Registrar
1. The Registrar team must be set up as a Student Admin
2. Student Admin Setting
3. Course Admin Setting
4. Select all of the courses/clerkships that they will be in charge of scheduling
---

### Access for PAE Staff

1. PAE staff access is very different based on the user and their needs
2. ONLY Dan Trujillo and Anthony Masseria need Student Admin and Course Admin Access all other PAE people should have Course Admin access only
    - Student Admin Access
    - Course Admin Access
3. PAE staff will require access to all courses listed in MedHub.

---

### Access for CAITS staff
1. CAITS personnel with Course Admin access to all courses (no student admin access):
2. Provide:  Student demographics, Eval-Viewing, Eval-Reports, Conference, Procedures, and Reports.
3. Do NOT Provide:  **Settings/List, Eval - Forms, Eval - Delivery, Schedules-Definitions.**       

Figure 14-CAITS Access-Course Admin access only

---

### Access for BI staff   
1. Course Admin all programs (May need to be revised- 11/9/17)

Figure 15-Student Admin and Course Admin access for BI Staff.

2. BI staff may need the additional settings of Evaluation Viewing and Evaluation reports but, should be limited to only a couple users. So, students working in BI probably shouldn’t have this access.

**Reason:**
Need: access to this functionality to validate to and reconcile data that I gather from the database.

Have: access to evaluation data on the database side. Once data is received, used front end reports to validate the results and the various data fields.

---

### Access for Curriculum Coordinator
1. Student Admin Setting
2. Course Admin Setting.

---

### Access for Non-Standard MedHub Users

1. If an individual requests access to Medhub and they are not faculty, a student, or clerkship coordinator they will be subject to the: 
[IU School of Medicine Policy on Access to MedHub](https://iu.box.com/s/qaya9ncfnbxilmglskdx1qw7z3wxqkeo)
2. They must fill out the:
[MedHub Request for Access Form](https://iu.box.com/s/31wqb5afyqffmol3lnvl3s1ulb29ui57) and complete form and the requested tutorials, linked therein including reading and completing the MedHub Access Policy form.
3. Once the requestor fills out the form they need to attach it to a [MedHub Help Request](https://iu.edu/~iusom/medhub/) Ticket
4. Once the form is received (via MedHub Help Ticket) a MedHub Administrator (UME ADMIN) will verify that the requestor has completed the requested tutorials by entering the requestor’s IU username at: https://iu.edu/~usssapps/tools/compliance-lookup which will show that the individual has completed the Acceptable Use and FERPA agreements.
5. The MedHub Administrator will open the completed form and enter the date that the request was completed and the date that an email was sent to the requestor confirming their MedHub access.
6. The MedHub Administrator will put a completed copy in BOX https://iu.box.com/s/exgkis09ajv05ed14jloh7oo7him090c
7. For the time being it is also requested that you print/send a paper copy to Joel Smith who will hold hard copies of these completed forms until such time that we are comfortable going paperless with this MedHub Access Request Process

### Adding Sites

1. To add a new site, login to MedHub using your Student Admin(IUSM) Profile
2. Under the Site Management menu, select **Site List.**

Figure 16-Student Admin Settings-School Settings

3. Review the current list of sites to make sure this site is not already in the system.
Figure 17-Site List
4. If the site needs to be added, verification is needed that an existing and current affiliation agreement is on file. Affiliation Agreements are maintained by the Medical Student Services Coordinator (currently John Keller) and housed in the Box folder: [IUSM-UME Affiliation Agreements](https://iu.box.com/s/2fwzkgn4i9ooult2qhejymxis5wdnd0j)
5. If the affiliation agreement is on file, the expiration is listed in the document file description appearing under the title in Box. Use the document to verify the address before adding to MedHub. If an agreement is not on file, let the requester know one must be in place before adding to the system.
6. Select the +Add New Site button at the bottom of the page (or Top).

Figure 18-Site functionality
7. Enter the Site Name, Short Name (that will appear on reports) and an Abbreviation (something that is recognizable as this will appear on the service key). All names will need to be unique to the system.

Figure 19-Site Creation
8. Most site types will be selected as Offsite – Affiliated. Internal – IUSM is for downtown hospitals on the IU campus only. Offsite – Non-Affiliated is used for locations without an affiliation agreement (only being used for Service Learning sites).
9. Course access can be limited to a specific course if no other course will be using the site.

Figure 20-Site List
The Site Address is required and any notes can be added at the bottom of the form. 
10.Select Submit at the bottom to add the site.
	

Figure 21-Site Profile Setup
11. After the site has been added, click on the link for the site’s name. On the right side of the page, there is a menu for Contracts/Affiliation Agreements. Select the +Add Contract/Agreement button to add the contract title (name of site) and affiliation agreement expiration date to allow for future monitoring of affiliation agreements.

Figure 22-Adding Affiliation Agreements-Sites

---
---

## Default Course Settings

### General
#### Administrators
1. Primary Coordinator - Statewide Coordinator
2. Backup Coordinator - As of 8/16/18, this setting should not be used for regional coordinators.
    - These people receive notices from MedHub(ex. Insufficient contact).

---
> **Note:** Specific access is granted in the individual's Course Admin role.
---

---
> **Note:** For Indy Courses, we may want this to be the GME Residency Coordinator.  If GME and UME set each other up as backup coordinators, that would allow the Statewide Clerkship Coordinators (on the UME side) to run Residency Compliance reporting themselves, and provide the Residency Coordinators with access to the UME side of MedHub.
--- 

#### Course Directors/Associate Course Directors
##### Approved Access in MedHub.

The following roles will have access to the following:
1. Course Director: Always set to the Statewide Course and/or Clerkship Director.
2. Associate Course Directors: Should be set as follows:
    - Assistant Statewide Course Directors
    - Vice Chair of Education
    - Department Chair
    - Regional Campus Director(as applicable)
    - Phase Dean
    - Phase 1
    - Phase 2
    - Phase 3
    - Brad Allen

---
> **Note:** Site Leaders cannot be set up as an associate course director in MedHub because this would provide them with access to the Faculty/Course evaluations.  The seven access points above are all or nothing in MedHub – an individual gets access to all seven or none of the seven items.
---

---
> **Note:** Phase 3 Mandatory Clerkships should follow Phase 2 model.
EM, Rady, Sub-I
---

| Clinical Science                  | Name                | Course/Clerkship                    |
|-----------------------------------|---------------------|-------------------------------------|
| Anatomy & Cell Biology            | Andrew Deane        | Human Structure                     |
| Anesthesia                        | Sally Ann Mitchell  | Anesthesia                          |
| Biochemistry/Molecular Biology    | Maureen Harrington  | MCT                                 |
| Emergency Medicine                | Megan Palmer        | N/A (not in MedHub)                 |
| Family Medicine                   | Scott Renshaw       | Family Medicine Clerkship / Family Medicine Sub-I Clerkship |
| General Surgery                   | Dimitrios Stefanidis | Surgery                            |
| Health Policy & Management        | Colleen O'Brien     | —                                   |
| Hematology/Oncology               | Jennifer Schwartz   | All Phase 3 clerkships              |
| Infectious Diseases               | Brad Allen          | ????? All courses/clerkships        |
| Microbiology & Immunology         | Margaret Bauer      | Host Defense                        |
| Pediatric Endocrinology/Diabetology | Emily Walvoord    | —                                   |
| Pediatric Hematology/Oncology     | Jamie Renbarger     | —                                   |
| Pediatric Pulmonology             | Michelle Howenstine | —                                   |
| Pediatrics                        | Bobbi Byrne         | Pediatrics                          |
| Pharmacology & Toxicology         | Jennelle Richardson | —                                   |
| Medicine                          | John Buckley        | Medicine Clerkship / Medicine Sub-I Clerkship |
| Radiology & Imaging Sciences      | Richard Gunderman   | Radiology Clerkship                 |

---
> **Note:** If there is a Vice Chair for Education, we do not need a Chair slot. 
---

#### Adding Directors and Coordinators
1. Grading
    - Enable gradebook - not used

### Schedules
1. General Schedules Settings
    - Email Students Curriculum Objectives (do not email objectives)

---
> **Note:** This should only be used if we do not need attestations. This is great for tracking if the link or document was accessed, but there is not confirmation that the information was read. The benefit of this method is that you can actually email the documents(s) to the student.  To use this, we must upload or link to the Curriculum Objectives/Goals for each course.
---

2. Rotation Schedules
|||
|-|-|
|**Default Schedule View:**| By Service|
|**Rotation Periods:**| Hide Unused Blocks|
|**Student Ordering:**| By Last Name|

### Procedures
1. Procedure Form Setting

| Section | Setting | Option/Value | Notes |
|----------|----------|--------------|--------|
| **A. Procedure Form Setting** | Supervisor Menu | Only Faculty in Course | — |
|  | Include Residents in Supervisor List | ✅ Yes | — |
|  | Track “Visit Types” | 🚫 Do not track | Family Medicine may want to use this option (Well/Sick Visit or Preventative/Problem Visit). |
|  | Enable “Case Summary” field | 🚫 No | Not needed; there is a comment field. If turned on, students can type a case summary/narrative with a limit. |
|  | Include Clinics in Location List | 🚫 No | If a course has defined clinics, check this box (may be used by Internal Medicine and/or Family Medicine). |
|  | Include “Patient ID” in Log | 🚫 No | — |
|  | Include “Patient Information” in Log | 🚫 No | Includes Age/Gender; does not include patient name. |
| **B. Procedure Types** | Maximum Procedure Types per Form | 1 | — |
|  | Force at least One (1) Procedure Type | ✅ Yes | Students must enter one and only one procedure per form. |
|  | Students can log “Other” Procedure Types | ✅ Yes | Students can log extra things they see/participate in; not required but allowed (Neelum, 5/30/17). |
|  | Procedure Roles | Performed ✅ / Assisted ✅ / Observed ✅ | Supports LCME requirement. OBGYN has a different workaround since MedHub doesn’t define roles by procedure. |
| **C. Diagnosis Types** | Diagnosis Requirement | Not using | Students are not required to enter a diagnosis (Neelum, 5/30/17). |
| **D. Evaluations and Verification** | Students Initiate Procedure Evaluations | 🚫 No | Students can’t initiate evaluations. If evaluations of procedure performance are required, a default form must be set. Currently not used (Neelum, 5/30/17). |
|  | Enable Procedure Verifications | ✅ Yes | — |

### Conferences
1. Will we use Conferences or Sessions?  Most schools use sessions, but we cannot track attendance with sessions.  Undecided at this time.

### Grading
1. If we are going to do final grade evaluation in MedHub, we can define the components of the final grade here. [Ex. Test Scores 60%, Lecture Attendance 25%, Education time 5%, etc.]   
2. MedHub does NOT do the grading calculations, but at least the criteria appears on the final evaluation to the Course Director.  

### Sessions
1. Are we using Sessions or Conferences?  Most schools use sessions, but sessions do not allow us to track attendance.  Undecided at this time.

|||
|-|-|
|**Send Email Alert to Instructors:**|	(do not send alert)|

---
> **Note:**  If we set this parameter, a notification will go out to the instructor that they are scheduled for a session xx days prior to the session; can be set to 1-14 days prior to the session.
---

###  Custom Alerts
1. Evaluations: New Evaluation Request (Standard)		
2. Evaluations: New Evaluation Request (Outside Evaluator)		
3. Evaluations: request to Identify Supervisors

---
> **Note:** PAE will do this if required for IUSM; if we want to add to the standard messages from MedHub, we can do so here; click the Preview and this will show you the standard form – anything we add here will be appended to the standard form(s).
---

### MedHub Admin Roles and Permissions

| **Role and Permission** | **MedHub Support Team** | **PAE** | **Curriculum and Registrar** | **Course Director / Associate Course Director** | **Statewide Clerkship Coordinator** | **Regional Coordinator** | **CAITS** | **BI** |
|--------------------------|-------------------------|----------|------------------------------|------------------------------------------------|------------------------------------|--------------------------|----------|------|
| **STUDENT ADMIN** | | | | | | | | |
| Security | ☑️ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Student Demographics | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Evaluations–Viewing | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Evaluations–Forms | ☑️ | ☑️ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Evaluations–Delivery | ☑️ | ☑️ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Evaluations–Reports | ☑️ | ☑️ | ☐ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Settings/Lists | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Schedules–Definition | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☐ | ☐ | ☐ |
| Reports | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☐ | ☐ | ☐ |
| **COURSE ADMIN** | | | | | | | | |
| Settings/Lists | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☐ | ☐ |
| Student Demographics | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☐ | ☐ |
| Evaluations–Viewing | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☑️ | ☑️ |
| Evaluations–Forms | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☐ | ☐ |
| Evaluations–Delivery | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☐ | ☐ |
| Evaluations–Reports | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☑️ | ☑️ |
| Schedules–Definition | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☑️ | ☑️ |
| Conferences | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☑️ | ☑️ |
| Procedures | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☑️ | ☑️ |
| Reports | ☑️ | ☑️ | ☑️ | ☐ | ☐ | ☑️ | ☑️ | ☑️ |

What do those MedHub Roles and Permissions Mean?

#### **Student Administrator**

    - Student Administrators (i.e. Dean's office ) have school-level access. Users of this type can view demographic information for any 
    - Student within the school (if that access is granted at the user level) and view/modify evaluations delivered by other Student Administrators (not 
delivered at the course level – if that access is granted at the user level). These users can also run reports for any course or 
    - Student across the entire school. 

Settings for Student Administrators can only be found from within the Student Administrator login. 

From the Home page, click on the 'Student Administrators' link within the 'Security' channel of the center column. 

The available access points are: 

**Security:** This grants Student Administrators the ability to create or inactivate other School/Course Coordinator across 
the institution. This also allows this user to grant and rescind different accesses for new and existing users.

**Settings/Lists:** This grants the Student Administrators the ability to modify or set school settings found in the “School 
Settings” link. This also allows the Student Administrator to modify any list in the “List Management” section. 

**Student Demographics:** – This grants the Student Administrators the ability to view demographics for all Students (current 
or historic) within the 'Student Management' section. They will also have access to modify any fields that are writable to the 
Student Administrator type. 

**Schedules (write access):** This grants the Student Administrators the ability to modify the rotation schedule for any 
course within the school. Please note, read access is automatically given to any user with Student Administrator access. 

**Evaluations:** This grants the Student Administrators the ability to create, deliver and view evaluations delivered by other 
Student Administrators. Evaluations delivered at the course level are not available to Student Administrators. 

**Reports:** This grants the Student Administrators the ability to run reports across any course and for any Student in the 
entire school. There may be additional reports available to the Student Administrator that are not available to the Course 
Coordinator. 

#### **Coordinator**

Course coordinators have course-level access. Users of this type can only view demographic information for Students currently 
enrolled in a course/clerkship that this Coordinator has access to view (if that access is granted at the user level). 

Settings for Course Coordinators can only be found from within the Student Administrator login. 

From the Home page, click on the 'Student Coordinators' link within the 'Security' channel of the center column. 

The available accesses are: 

**Settings/Lists:** This grants the Course Coordinators the ability to modify or set course settings found in the “Clerkship 
Settings” link on the Home page. From this page, the primary Course Coordinator and the primary and Associate Course 
Directors may be set, along with a host of other settings. 

**Student Demographics:** This grants the Course Coordinator the ability to view demographics for Students who are 
enrolled in their course within the 'Student Management' section. Students who have recently completed the course will be 
available to the Course Coordinator up to 180 days after the course end date (these inactive Students' names will be grayed-out 
on the pull-down menu). They will also have access to modify any fields that are writable to the Course Coordinator type for the Students 
that are viewable to them. 

**Evaluations:** This grants the Course Coordinators the ability to create, deliver and view evaluations delivered by other 
Course Coordinators. Evaluations delivered at the course level are not available to Student Administrators. 

**Schedules:** This grants the Course Coordinators the ability to modify the rotation schedule for their course. 

**Conferences:** This grants the Course Coordinators the ability to modify the conference schedule for their course. It also 
allows the Course Coordinator to take attendance for all conferences (current and historic – not future) in their course. 

**Procedures:** This grants the Course Coordinators the ability to view logged procedures for all Students/Residents 
(current and historic) ever enrolled in the course. 

**Reports:** This grants the Course Coordinators the ability to run reports across any course they have access to. They can 
also run reports for any Students (current and historic) in their course only. 

### Setting up a Course

#### Go to **Site Management** (Student Admin)
1. Click on **add new course** at the bottom of the screen.
2. Enter the **Course Name**
3. Enter the abbreviation (Course Code, 93ZE…., etc.)
4. Add a course parent if applicable
5. Select appropriate campus
6. Select the appropriate class years under group

#### Linking Evaluations to a Course

1. Go to Evaluations Tab (Student Admin)
2. Select Manage Evaluation Forms
3. Assuming it has already been created by the PAE team  select the appropriate form by clicking on it.
4. On the modify form screen click Update Course List.
5. Select the appropriate course from the list of courses then then click submit at the bottom of the screen.
6. When you update the course access it should be set to Read-Only.

#### Setting up RCEs(Procedures) in a Course
1. Click **Course Settings** under Site Management (Course Admin).
2. Select the **Procedures** tab.
3. Select **Only Faculty** in Course on Supervisor menu option.
4. Click **Include Residents** in Supervisor list
5. Click **Require Supervisor* when logging procedures.
6. Set Maximum procedure types per form to 1
7. Check Force at least One Procedure type
8. Check verify and enable for the various roles.  What you check depends on requirements of the course.
9. Select Enable Procedure Verification.

#### Adding RCEs to a course (Course Admin)

**Option 1**- Modify Procedure Type List-Copy from another course.  This should only be used if you are using the exact same procedures for a new course that are in another course.
    - Select the course
 
**Option 2** - Modify Procedure Type List-Add Procedure Type
    - Enter the procedure name
    - Click or unclick verify procedure depending on whether it needs to be verified or not.
    - Click submit and/or select/deselect Add another procedure type.
 
**Option 3** - Modify Procedure Type List-Import Procedure Types List
    - Click download Import Template
    - Add Procedure names to template
    - Save template
    - Upload Populated Template










