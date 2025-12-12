## 6.1 Purpose

The Outlook workflow manages intake, sorting, and tracking of all MD Student News submissions.

## 6.2 Scope

Applies to all staff handling the MDS News inbox and submission folders.

## 6.3 Prerequisites

- Access to the shared inbox  
- Knowledge of weekly schedule  
- Access to Smartsheet  

## 6.4 Folder Structure

Create a folder for each edition:

>[!Note]
> **Example:** 2025-07-22 Edition

## 6.5 Organizing Submissions

1. Open MDS News inbox.  
2. Create the weekly folder.  
3. Move all applicable submissions into the folder.  
4. Verify each entry exists in Smartsheet.

## 6.6 Handling Repeat Submissions

1. Identify repeat date in email.  
2. Add repeat entry in Smartsheet.  
3. Copy the submission into the future week's folder.  
4. Maintain original in current week folder.

## 6.7 Checking for Corrections or Changes

- Review for corrected times, locations, or updates.  
- Update Smartsheet and Outlook folders as needed.  
- Notify Communications Specialist if content changes significantly.

## 6.8 Pre-Newsletter Inbox Review

Ensure:

- All submissions sorted  
- Repeat items scheduled  
- Corrections processed  
- No orphaned emails  

## 6.9 Outcome

A clear, organized inbox ensuring accurate newsletter preparation.

## 6.10 Workflow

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
  G[Pre-newsletter inbox review: ensure all submissions sorted, repeat items scheduled, auto-responses processed, no orphaned emails]
  H[Outcome: Clear, organized inbox for accurate newsletter preparation]
  End([End])

  Start --> A --> B --> C --> D --> E
  E -->|Yes| E_yes --> E_add --> E_copy --> E_keep --> D
  E -->|No| F
  D --> F
  F --> F_review --> F_update --> F_decide
  F_decide -->|Yes| F_notify --> G
  F_decide -->|No| G
  G --> H --> End


```