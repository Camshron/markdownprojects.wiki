```mermaid
 flowchart TD

  Start((Start))
  End((End))

  %% subgraphs (independent branches)
  subgraph PREP["Setting Up New Employee Workspace"]
    direction TB
    P1[Prepare office: monitors dock keyboard mouse webcam speaker]
    P2[Verify device connectivity]
    P1 --> P2
  end

  subgraph ASSIGN["Assign a Computer"]
    direction TB
    A1[Wipe laptop with damp microfiber cloth]
    A2[Assign laptop to employee]
    A3[Confirm HTS and Service Tag]
    A4[Update lifecycle tracking guide]
    A1 --> A2 --> A3 --> A4
  end

  subgraph LOGIN["Initial Log-In Assistance"]
    direction TB
    L1[Connect to eduroam or wired network]
    L2[Log into eduroam with full email and password]
    L3[Return to login screen and sign in with username and password]
    Vlogin{Login successful?}
    L1 --> L2 --> L3 --> Vlogin
    Vlogin -->|Yes| L_done[Log-in completed]
    Vlogin -->|No| L1
  end

  subgraph PRINT["Granting Printer Access"]
    direction TB
    PR1[Connect to IU network]
    PR2[Open Universal Print path in File Explorer]
    PR3[Install IU Universal Print Queue from Software Center if needed]
    PR4[Contact htshelp@iu.edu if still failing]
    Vprinter{Printer available?}
    PR1 --> PR2 --> Vprinter
    Vprinter -->|Yes| PR_done[Printer available]
    Vprinter -->|No| PR3 --> PR2
    Vprinter -->|Still No| PR4
  end

  subgraph PHONE["Assigning a Phone Number"]
    direction TB
    PH1[Open Telecom Services Request]
    PH2[Select Internal Services Requests then Internal to IU]
    PH3[Open Teams Calls Service Request]
    PH4[Fill Teams Calls request with required fields]
    PH5[Submit request]
    PH6[CAITS assigns phone number]
    PH7[Notify employee and instruct 911 acknowledgement]
    PH8[Phone activates after acknowledgement]
    PH1 --> PH2 --> PH3 --> PH4 --> PH5 --> PH6 --> PH7 --> PH8
  end

  %% Start branches to each subgraph entry (independent)
  Start --> P1
  Start --> A1
  Start --> L1
  Start --> PR1
  Start --> PH1

  %% converge each branch to End (use final/completion nodes where appropriate)
  P2 --> End
  A4 --> End
  L_done --> End
  PR_done --> End
  PH8 --> End

  %% Optional fallback path preserved (login repeated failures -> printer help)
  Vlogin -- Repeated failures --> PR4



```
```mermaid
  flowchart TD

  %% simple header styling GitHub supports
  classDef header fill=#eee,stroke=#666,stroke-width=1px;

  %% global start / end
  Start((Start))
  End((End))

  %% Header row (above each subgraph)
  H_PREP[== Setting Up New Employee Workspace ==]
  H_ASSIGN[== Assign a Computer ==]
  H_LOGIN[== Initial Log-In Assistance ==]
  H_PRINT[== Granting Printer Access ==]
  H_PHONE[== Assigning a Phone Number ==]

  class H_PREP,H_ASSIGN,H_LOGIN,H_PRINT,H_PHONE header

  %% Place headers above their subgraphs (helps layout)
  H_PREP --> PREP
  H_ASSIGN --> ASSIGN
  H_LOGIN --> LOGIN
  H_PRINT --> PRINT
  H_PHONE --> PHONE

  %% Subgraph: PREP
  subgraph PREP
    direction TB
    P1[Prepare office: monitors dock keyboard mouse webcam speaker]
    P2[Verify device connectivity]
    P1 --> P2
  end

  %% Subgraph: ASSIGN
  subgraph ASSIGN
    direction TB
    A1[Wipe laptop with damp microfiber cloth]
    A2[Assign laptop to employee]
    A3[Confirm HTS and Service Tag]
    A4[Update lifecycle tracking guide]
    A1 --> A2 --> A3 --> A4
  end

  %% Subgraph: LOGIN
  subgraph LOGIN
    direction TB
    L1[Connect to eduroam or wired network]
    L2[Log into eduroam with full email and password]
    L3[Return to login screen and sign in with username and password]
    Vlogin{Login successful?}
    L1 --> L2 --> L3 --> Vlogin
    Vlogin -->|Yes| L_done[Log-in completed]
    Vlogin -->|No| L1
  end

  %% Subgraph: PRINT
  subgraph PRINT
    direction TB
    PR1[Connect to IU network]
    PR2[Open Universal Print path in File Explorer]
    PR3[Install IU Universal Print Queue from Software Center if needed]
    PR4[Contact htshelp@iu.edu if still failing]
    Vprinter{Printer available?}
    PR1 --> PR2 --> Vprinter
    Vprinter -->|Yes| PR_done[Printer available]
    Vprinter -->|No| PR3 --> PR2
    Vprinter -->|Still No| PR4
  end

  %% Subgraph: PHONE
  subgraph PHONE
    direction TB
    PH1[Open Telecom Services Request]
    PH2[Select Internal Services Requests then Internal to IU]
    PH3[Open Teams Calls Service Request]
    PH4[Fill Teams Calls request with required fields]
    PH5[Submit request]
    PH6[CAITS assigns phone number]
    PH7[Notify employee and instruct 911 acknowledgement]
    PH8[Phone activates after acknowledgement]
    PH1 --> PH2 --> PH3 --> PH4 --> PH5 --> PH6 --> PH7 --> PH8
  end

  %% Start branches to each subgraph entry (independent)
  Start --> P1
  Start --> A1
  Start --> L1
  Start --> PR1
  Start --> PH1

  %% converge each branch to End (use final/completion nodes where appropriate)
  P2 --> End
  A4 --> End
  L_done --> End
  PR_done --> End
  PH8 --> End

  %% preserve fallback
  Vlogin -- Repeated failures --> PR4





```
