# Onboarding Workflows

## Workspace Preparation

```mermaid
 flowchart TD
  Start((Start))
  End((Workspace Ready))

  P1[Set up monitors, dock, keyboard, mouse, webcam, speaker]
  P2[Verify all peripherals power on and connect]

  Start --> P1 --> P2 --> End

```

## Computer Assignment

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
