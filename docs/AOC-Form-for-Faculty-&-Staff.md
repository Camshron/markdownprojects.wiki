## Purpose

This document provides standardized instructions for submitting an Area of Concern (AOC) through the designated Smartsheet form. It ensures issuers enter required information accurately and completely prior to submission.

## Scope

This procedure applies to all faculty, staff, or authorized individuals responsible for issuing an AOC for a medical student.

## Procedure

> [!Caution]
> There is no **Save for Later** option - you must have all the information that you intend to share ready before submitting. Fields marked with a red asterisk required.

### 1. [Go to the form](https://app.smartsheet.com/b/form/b7badc12ab6142d1b2751ecd2b5a357c) 

<img width="250" height="325" alt="image" src="https://github.com/user-attachments/assets/1ce1f069-35d6-48a8-a53b-ad9fb9dd2427" />


### 2. **Complete** the Student Information Section

**Enter** the required student details in the corresponding fields:

- **University ID** (if known)
- **Student First and Last Name**
- **Student Email Address**
- **Course / Clerkship / Elective / Other**
- **Phase of curriculum**

**Ensure** all required fields are completed before proceeding.

### 3. **Fill** out the Issuer Information: 
- **Who is issuing the AOC?** 
- **Issuer email address** 
- **Has the issuer discussed AOC with the student?** 
    - Check the box to indicate if you have done so.  

> [!note] 
> Do not submit an AOC until you have discussed it with the student.
      

<img width="400" height="200" alt="image" src="https://github.com/user-attachments/assets/2be9070b-895b-4145-bbc3-0bd3ab2c6926" />


### 4. **Add** Competency and Comments:
   - **Competency**
   - **Additional competencies to address?** [Checkbox]
     - Click the checkbox.
     - Add up to two more competencies if needed.
   - **Issuer Comments**

<img width="350" height="454" alt="image" src="https://github.com/user-attachments/assets/87c88cc0-cd68-4de4-b6ae-81fb368343dd" />


### 5. **Upload** a Word document with additional comments or other supporting materials. 
   - If you choose to upload further documentation, use the naming convention below. 
   - Suggested Naming convention for the file  
     - Ex. ```AOC_JS_1-30-25.docx```
   - The suggested file name is short for Area of Concern, followed by the student’s initials and the current date.  

> [!note]
> Ensure the file accurately reflects the student’s initials and the date of the AOC submission.

### 6. **Click** Submit

# Faculty & Staff AOC Workflow

```mermaid

flowchart TD
    A([Start: Prepare to submit an AOC]) --> B["Gather all information and supporting materials before starting"]

    B --> C{"Do you have everything ready?"}
    C -->|No| D["Collect missing student details, issuer details, competency information, comments, and any supporting files"]
    D --> B

    C -->|Yes| E["Go to the designated Smartsheet AOC form"]

    E --> F["Complete Student Information section"]
    F --> G["Enter University ID, if known"]
    G --> H["Enter Student First and Last Name"]
    H --> I["Enter Student Email Address"]
    I --> J["Enter Course, Clerkship, Elective, or Other"]
    J --> K["Select Phase of Curriculum"]

    K --> L{"Are all required student fields complete?"}
    L -->|No| F
    L -->|Yes| M["Complete Issuer Information section"]

    M --> N["Enter who is issuing the AOC"]
    N --> O["Enter issuer email address"]
    O --> P{"Has the issuer discussed the AOC with the student?"}

    P -->|No| Q["Discuss the AOC with the student before submitting"]
    Q --> P

    P -->|Yes| R["Check the box confirming the AOC was discussed with the student"]

    R --> S["Add Competency and Comments"]
    S --> T["Select Competency"]
    T --> U{"Are there additional competencies to address?"}

    U -->|Yes| V["Check the additional competencies box"]
    V --> W["Add up to two more competencies"]
    W --> X["Enter Issuer Comments"]

    U -->|No| X["Enter Issuer Comments"]

    X --> Y{"Upload supporting documentation?"}

    Y -->|Yes| Z["Upload Word document with additional comments or supporting materials"]
    Z --> AA["Use file naming convention:<br><br>AOC_(student initials)_(Date)<br><br>Example: AOC_JS_1-30-25.docx"]
    AA --> AB["Confirm file name accurately reflects student initials and AOC submission date"]

    Y -->|No| AC["Review form for completeness"]
    AB --> AC

    AC --> AD{"Are all required fields marked with a red asterisk complete?"}
    AD -->|No| AE["Complete missing required fields"]
    AE --> AC

    AD -->|Yes| AF["Click Submit"]
    AF --> AG([AOC submitted])











```
 