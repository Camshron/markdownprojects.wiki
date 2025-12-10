## Introduction

### Purpose

To document the the step-by-step process for setting up a new employee's workspace.

- Assigning technology
- Assisting with initial log-in.  
- Providing printer access, and assigning a phone number.

#### Responsibilities

**Role:** Curriculum Data Coordinator

**Primary Responsibility:** Oversee and complete all onboarding workspace setup tasks.

### Definitions

|Term|Definition|
|----|----------|
|**Eduroam**|The standard Wi-Fi connection on the Indiana University Campus, IU Indianapolis, Regional Campuses, and many other universities in the United States and worldwide.|
|**HTS Number**|The number HTS generated to identify and track employee laptops.|
|**Laptop Life-Cycling**|Trading in an old laptop that has an expired warranty for a brand new laptop.|
|**Onboarding**| The action or process of integrating a new employee into an organization.|
|**S/T(Service Tag)**| The alphanumeric code determines when a laptop warranty expires.|

--- 
## Procedure

### Setting Up New Employee Workspace

1. Prepare Office Space
   - Ensure the following equipment is available in the new employee's office:
      - Two monitors
      - Docking station
      - Mouse and keyboard
      - Web camera
      - Speaker

2. Device Connectivity
   - Verify that all devices connect and are operational.

### Assign a Computer to a New Employee


> [!Note] 
> Before assigning a laptop to a new employee make sure to wipe the computer down with a microfiber cloth that is slightly damp(wrung out so that it does > not drip). A Clorox wipe would be ok to use on the keys but not on the screen. 

1. Confirm Equipment Information.
   - Verify the HTS number with the new employee (indicated by the red label).
   - Confirm the Service Tag (ST #) with the new employee.
2. Update Lifecycle Tracking.
   - Enter and confirm user and laptop information in the Lifecycle Tracking Guide. Access the guide via the designated platform.
   - We keep an internal tracking guide that lets us know when each employees laptop is due to be life-cycled. 
     - [Computer Life-Cycle Tracking](https://app.smartsheet.com/sheets/9qxxw4pg32x8G7m6Xhc9pxJ7Vm95MX74v2vGwfV1)
     - [HTS Life-Cycle Tracking](https://tableau.bi.iu.edu/#/site/prd/views/HTSAssetInventory/Summary?:iid=1&:redirect=auth)

### Assisting New Employees with Initial Log-In

**Connect Laptop to Eduroam:**

1. Initial Log-In Steps
   - Instruct the employee to:
     - Select the Wi-Fi icon positioned at the bottom right corner of the screen. Log into the eduroam server using their full email address as the username.
     - Enter the password.
     - Return to the main login screen and log in using only their username and password.
2. Verification
   - Ensure that the employee has successfully logged into their laptop.

### Granting Printer Access to New Employees

1. Connect to the IU Network via Eduroam or Wired Network.  
2. Restart or Log Off/On, verify if it showed up.  

3. Copy/Paste this link into the address bar of file explorer and hit Enter. [\\universal.print.iu.edu\Universal_IU_Print](file://universal.print.iu.edu/Universal_IU_Print)  

4. If nothing shows up, please open the Software Center, by typing “Software Center” in the search bar.
5. Search for and download **IU Universal Print Queue**. 
6. Repeat step 3. 

> [!Note]
> If the employee still does not have access, after setup, contact [htshelp@iu.edu](htshelp@iu.edu) for assistance.
 
### Assigning a Phone Number to a New Employee

1. Access Telecom Services Request
     - [Navigate to Telecom Services Request](https://uits.iu.edu/services/wifi-and-networks/telecommunications/index.html).
2. Complete Service Request
     - **Click** on Internal Services Requests.
     - **Select** Internal to IU.
3. Initiate a Teams Calls Service Request
   - **Click** on Teams Calls Service Request.
   - **Fill out** the Teams Calls Service Request with the following values.

    | Field| Entry|
    |------|------|
    |Submitted For| Another User|
    |Account Number| 1280098|
    |Campus| IN-Indianapolis|
    |New phone number needed?|Yes|
    |Equipment| No - We just use headsets|
    |USB Type| Only required if requesting a phone|
    |Equipment Delivery| Only required if requesting a phone|
    |Details| Include building and office/cubicle number|

4. **Click** Submit.

### Phone Number Assignment & 911 Acknowledgement

1. You will be notified by **CAITS** once the new phone number has been assigned.

### Notify the Employee

1. Send the assigned phone number to the employee.
2. Instruct the employee to complete the 911 Acknowledgement using one of the methods below:

---    
> [!Important] 
> Activation Delayed Until Complete. The assigned phone number will **not be activated** until the employee completes the 911 Acknowledgement form.
---
**Direct Link:**

- Visit the [911 Acknowledgement Form](https://iunetworks-fireform.eas.iu.edu/online/form/authen/e911).

---
## Workflow

```mermaid

flowchart LR
  %% Top-level
  Start([Start]) --> Purpose[/"Purpose:\nDocument step-by-step process\nfor setting up a new employee workspace."/]
  Purpose --> AssignTech[/Assigning Technology:\ninitial log-in, printer, phone/]
  AssignTech --> Responsibilities["Role: Curriculum Data Coordinator\nPrimary: complete onboarding workspace setup"]
  Responsibilities --> DefinitionsSub

  subgraph DefinitionsSub["Definitions"]
    direction LR
    D1["Eduroam: campus Wi-Fi standard"]
    D2["HTS Number: laptop inventory ID"]
    D3["Laptop Life-Cycling: trade in expired-warranty laptops"]
    D4["Onboarding: integrate new employee"]
    D5["S/T (Service Tag): warranty identifier"]
  end

  DefinitionsSub --> Procedure[[Procedure:\nSet up new employee workspace]]

  %% Hardware & device steps
  Procedure --> Prep["Prepare Office Space:\n• 2 monitors\n• Docking station\n• Mouse & keyboard\n• Webcam\n• Speaker"]
  Prep --> DeviceConn["Verify device connectivity & operation"]

  DeviceConn --> AssignComputer["Assign computer to employee"]
  AssignComputer --> CleanNote["NOTE: Wipe with slightly damp microfiber cloth. Clorox OK for keys, NOT on screen."]
  AssignComputer --> ConfirmEquip["Confirm equipment info:\n• Verify HTS (red label)\n• Confirm Service Tag (ST #)"]
  ConfirmEquip --> UpdateLifecycle["Update Lifecycle Tracking Guide\n(enter user & laptop info)"]

  %% Login branch
  UpdateLifecycle --> Login["Initial Log-in (Eduroam)"]
  Login --> LoginSteps["1. Click Wi-Fi icon (bottom-right)\n2. Log into eduroam with full email\n3. Enter password\n4. Return to main login\n5. Sign in with username & password"]
  LoginSteps --> LoginVerify["Verify employee successfully logged in"]

  %% Printer branch
  LoginVerify --> Printer["Printer Access"]
  Printer --> NetConnect["Connect to IU network (Eduroam or Wired)"]
  NetConnect --> RestartCheck["Restart or log off/on; check for printer"]
  RestartCheck --> MapQueue["Map print queue:\n\\\\universal.print.iu.edu\\Universal_IU_Print"]
  MapQueue --> CheckFound{Did the queue appear?}
  CheckFound -- Yes --> PrinterDone["Printer access confirmed"]
  CheckFound -- No --> SoftwareCenter["Open 'Software Center' → install 'IU Universal Print Queue'"]
  SoftwareCenter --> RetryMap["Repeat mapping step"]
  RetryMap --> CheckAgain{Did it appear now?}
  CheckAgain -- Yes --> PrinterDone
  CheckAgain -- No --> HTSHelp["Contact htshelp@iu.edu"]
  HTSHelp --> PrinterDone

  %% Phone branch
  PrinterDone --> Phone["Phone assignment"]
  Phone --> Telecom["Open Telecom Services Request"]
  Telecom --> InternalService["Internal Services Requests → 'Internal to IU'"]
  InternalService --> TeamsRequest["Teams Calls Service Request"]
  TeamsRequest --> FillFields["Fill fields:\n- Submitted For: Another User\n- Account #: 1280098\n- Campus: IN-Indianapolis\n- New phone needed?: Yes\n- Equipment: No (headsets)\n- Details: building & office/cubicle #"]
  FillFields --> SubmitPhone["Click Submit"]
  SubmitPhone --> CAITS["CAITS assigns phone number (you will be notified)"]
  CAITS --> NotifyEmp["Send phone number to employee"]

  NotifyEmp --> Ack911["Employee completes 911 Acknowledgement?"]
  Ack911 -->|No| BlockActivation["Activation delayed until 911 acknowledgement is completed"]
  Ack911 -->|Yes| Activate["Phone activated"]
  BlockActivation --> FollowUp["Follow up with employee to complete 911 acknowledgement"]
  FollowUp --> Activate

  Activate --> End([End — Workspace setup complete])

  %% Styling notes
  classDef note fill:#fff3b0,stroke:#f2c94c;
  class CleanNote,HTSHelp,BlockActivation note
```