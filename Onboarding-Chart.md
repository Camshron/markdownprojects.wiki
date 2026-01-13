## Workspace Preparation

### Page: [Onboarding - Workspace Preparation](https://github.com/Camshron/markdownprojects/wiki/Operations-Technology-Onboarding-Wiki#1-setting-up-a-new-employee-workspace)
📌 **Purpose:** Physical readiness before system work begins.

```mermaid
 flowchart TD
  Start((Start))
  End((Workspace Ready))

  P1[Set up monitors, dock, keyboard, mouse, webcam, speaker]
  P2[Verify all peripherals power on and connect]

  Start --> P1 --> P2 --> End

```

## Computer Assignment

### Page: [Onboarding - Computer Assignment](https://github.com/Camshron/markdownprojects/wiki/Operations-Technology-Onboarding-Wiki#2-assign-a-computer-to-the-new-employee)
📌 **Purpose:** Asset control and accountability.

```mermaid
flowchart TD
  Start((Start))
  End((Computer Assigned))

  A1[Physically clean laptop]
  A2[Assign laptop to employee]
  A3[Confirm HTS & Service Tag]
  A4[Update lifecycle tracking documentation]

  Start --> A1 --> A2 --> A3 --> A4 --> End
```

## Initial Login Assistance

### Page: [Onboarding - Initial Login](https://github.com/Camshron/markdownprojects/wiki/Operations-Technology-Onboarding-Wiki#3-assisting-new-employees-with-initial-log-in)
📌 **Purpose:** Ensure employee can authenticate and access systems.

```mermaid
flowchart TD
  Start((Start))
  End((Login Successful))

  L1[Connect to eduroam or wired network]
  L2[Authenticate to eduroam using full email and password]
  L3[Return to login screen and sign in with username and password]
  Vlogin{Login successful?}

  Start --> L1 --> L2 --> L3 --> Vlogin
  Vlogin -->|Yes| End
  Vlogin -->|No| L4[Retry login steps or escalate to IT]
  L4 --> L1
```

### Page: [Granting Printer Access](https://github.com/Camshron/markdownprojects/wiki/Operations-Technology-Onboarding-Wiki#4-granting-printer-access)
📌 **Purpose:** Enable communication services

```mermaid
flowchart TD
  Start((Start))
  End((Printer Available))

  PR1[Confirm IU network connectivity]
  PR2[Open Universal Print path in File Explorer]
  Vprinter{Printer available?}

  Start --> PR1 --> PR2 --> Vprinter
  Vprinter -->|Yes| End
  Vprinter -->|No| PR3[Install IU Universal Print Queue via Software Center]
  PR3 --> PR2
```

#### Page: [Phone Number Assignment](https://github.com/Camshron/markdownprojects/wiki/Operations-Technology-Onboarding-Wiki#5-assigning-a-phone-number)
📌 **Purpose:** Enable communication services

```mermaid
flowchart TD
  Start((Start))
  End((Phone Active))

  PH1[Open Telecom Services Request]
  PH2[Select Internal Services → Teams Calls request]
  PH3[Complete and submit request]
  PH4[CAITS assigns phone number]
  PH5[Notify employee and confirm 911 acknowledgement]
  PH6[Phone activates after acknowledgement]

  Start --> PH1 --> PH2 --> PH3 --> PH4 --> PH5 --> PH6 --> End
```
