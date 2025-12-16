## 6.1 Prerequisites

- Access to the shared inbox  
- Knowledge of weekly schedule  
- Access to Smartsheet  

## 6.2 Folder Structure

Create a folder for each edition:

>[!Note]
> **Example:** 2025-07-22 Edition

## 6.3 Organizing Submissions

1. Open MDS News inbox.  
2. Create the weekly folder.  
3. Move all applicable submissions into the folder.  
4. Verify each entry exists in Smartsheet.

## 6.4 Handling Repeat Submissions

1. Identify repeat date in email.  
2. Add repeat entry in Smartsheet.  
3. Copy the submission into the future week's folder.  
4. Maintain original in current week folder.

## 6.5 Checking for Corrections or Changes

- Review for corrected times, locations, or updates.  
- Update Smartsheet and Outlook folders as needed.  
- Notify Communications Specialist if content changes significantly.

## 6.6 Pre-Newsletter Inbox Review

Ensure:

- All submissions sorted  
- Repeat items scheduled  
- Corrections processed  
- No orphaned emails  

## 6.7 Outcome

A clear, organized inbox ensuring accurate newsletter preparation.

## 6.8 Workflow

```mermaid
flowchart TD
  Start([Start])
  A[Open MDS News inbox]
  B[Create weekly folder]
  C[Move applicable submissions into folder]
  D[Verify each entry exists in Smartsheet]
  E{Repeat submission?}
  E_yes[Identify repeat date in email]
  E_add[Add repeat entry in Smartsheet]
  E_copy[Copy submission into future week's folder]
  E_keep[Maintain original in current week folder]
  F[Check for Corrections or Changes]
  F_review[Review for corrected times, locations, or updates]
  F_update[Update Smartsheet and Outlook folders as needed]
  F_decide{Significant content change?}
  F_notify[Notify Communications Specialist]

  G1[Confirm all submissions are sorted into correct folders]
  G2[Ensure repeat items are scheduled appropriately]
  G3[Process auto-responses]
  G4[Check for stray or orphaned emails]

  H[Outcome: Clear, organized inbox for accurate newsletter preparation]
  End([End])

  Start --> A --> B --> C --> D --> E
  E -->|Yes| E_yes --> E_add --> E_copy --> E_keep --> D
  E -->|No| F
  D --> F
  F --> F_review --> F_update --> F_decide
  F_decide -->|Yes| F_notify --> G1
  F_decide -->|No| G1
  G1 --> G2 --> G3 --> G4 --> H --> End

```