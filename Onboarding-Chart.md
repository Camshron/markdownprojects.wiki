```mermaid
  flowchart TD
  Start((Start))

  subgraph PREP["Setting Up New Employee Workspace"]
    P1[Prepare office: monitors dock keyboard mouse webcam speaker]
    P2[Verify device connectivity]
  end

  subgraph ASSIGN["Assign a Computer"]
    A1[Wipe laptop with damp microfiber cloth]
    A2[Assign laptop to employee]
    A3[Confirm HTS and Service Tag]
    A4[Update lifecycle tracking guide]
  end

  subgraph LOGIN["Initial Log-In Assistance"]
    L1[Connect to eduroam or wired network]
    L2[Log into eduroam with full email and password]
    L3[Return to login screen and sign in with username and password]
    Vlogin{Login successful?}
  end

  subgraph PRINT["Granting Printer Access"]
    PR1[Connect to IU network]
    PR2[Open Universal Print path in File Explorer]
    PR3[Install IU Universal Print Queue from Software Center if needed]
    PR4[Contact htshelp@iu.edu if still failing]
    Vprinter{Printer available?}
  end

  subgraph PHONE["Assigning a Phone Number"]
    PH1[Open Telecom Services Request]
    PH2[Select Internal Services Requests then Internal to IU]
    PH3[Open Teams Calls Service Request]
    PH4[Fill Teams Calls request with required fields]
    PH5[Submit request]
    PH6[CAITS assigns phone number]
    PH7[Notify employee and instruct 911 acknowledgement]
    PH8[Phone activates after acknowledgement]
  end

  End((End))

  %% main flow
  Start --> P1 --> P2 --> A1 --> A2 --> A3 --> A4 --> L1
  L1 --> L2 --> L3 --> Vlogin
  Vlogin -->|Yes| PR1
  Vlogin -->|No| L1

  PR1 --> PR2 --> Vprinter
  Vprinter -->|Yes| PH1
  Vprinter -->|No| PR3 --> PR2
  Vprinter -->|Still No| PR4

  PH1 --> PH2 --> PH3 --> PH4 --> PH5 --> PH6 --> PH7 --> PH8 --> End

  %% fallback
  Vlogin -- Repeated failures --> PR4


```
