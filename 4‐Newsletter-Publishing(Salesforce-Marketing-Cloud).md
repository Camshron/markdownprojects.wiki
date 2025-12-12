## 4.1 Purpose

Defines procedures for preparing and sending MD Student News newsletters.

## 4.2 Scope

Covers weekly editions, phase-specific versions, stakeholder versions, and LOA versions.

## 4.3 Prerequisites

- Salesforce access and compliance training  
- Access to publication lists and data extensions  
- Access to Smartsheet and Outlook  

## 4.4 Folder Structure

```
Email Studio
└── Content
    └── Folder named by date (YYYY-MM-DD)
```

## 4.5 Editing Newsletter Draft

1. Open newsletter draft.
2. Insert content from editorial calendar.
3. Ensure formatting consistency.
4. Save changes frequently.

## 4.6 Required Versions

1. Stakeholders version  
2. Phase-specific versions (P1Y1, P1Y2, Phase 2, Phase 3)  
3. LOA version  

> [!Important]
> Transactional template required for student communications.

## 4.7 Stakeholders Version

### Data Extensions

### Publication List

MD Student News Stakeholders

### Procedure

- Use Commercial template  
- Insert all content  
- Schedule for Monday at 5:30 PM ET  

## 4.8 Phase-Specific Versions

### Data Extension Paths

```
└─IN-MED
    └─MD Student News Events
       └─AY 2025-2026  
          |P1Y1_Class of 2029_0725
          |P1Y2_Class of 2028
          |P2_Class of 2027
          |P3_Class of 2026
          |LOAs_0825  

```


### Procedure

- Start from stakeholder version  
- Remove unrelated items  
- Apply Transactional template  
- Select correct Data Extension  
- Schedule at 5:30 PM ET  

## 4.10 Weekly Events Newsletter

- Sent Tuesdays at 3:00 PM ET  
- Uses Commercial template  
- Publication List: Student Events  

## 4.11 Pre-Delivery Review

Checklist includes:

- Correct template  
- Correct publication list  
- Working links  
- No missing content  
- Listed dates are correct
- Correct spelling & grammar

## 4.12 Outcome

Ensures MD Student News is accurate, segmented correctly, and delivered on schedule.

## 4.13 Workflow

```mermaid

flowchart TD
  Start([Start])
  A[Open newsletter draft]
  B[Insert content from editorial calendar]
  C[Ensure formatting consistency]
  D[Save changes frequently]
  E[Create required versions: Stakeholders, Phase-specific, LOA, Transactional template for students]
  E1{Which version to prepare?}
  V1[Stakeholders version]
  V1_steps[Use Commercial template, Insert all content, Schedule Monday at 5:30 PM ET, Data Extensions: Publication List, MD Student News Stakeholders]
  V2[Phase-specific version]
  V2_steps[Start from stakeholder version, Remove unrelated items, Apply Transactional template, Select correct Data Extension path, Schedule at 5:30 PM ET]
  V2_path[Data Extension path example: IN-MED > MD Student News Events > AY 2025-2026 > P1Y1 P1Y2 P2 P3 LOAs]
  V3[LOA version]
  V3_steps[Create from stakeholder version, Include LOA items, Apply appropriate template and data extension]
  V4[Transactional/Student communications]
  V4_steps[Use Transactional template, Ensure student transactional template applied]
  W[Weekly Events Newsletter setup]
  W_steps[Sent Tuesdays at 3:00 PM ET, Uses Commercial template, Publication List: Student Events]
  Q[Pre-delivery review checklist]
  Q_checks[Confirm correct template, Confirm correct publication list, Verify working links, No missing content, Dates correct, Spelling and grammar clean]
  G{Pre-delivery checks pass?}
  G_yes[Proceed to publish and send]
  G_no[Fix issues and repeat pre-delivery review]
  Outcome[Outcome: MD Student News is accurate, segmented correctly, and delivered on schedule]
  End([End])

  Start --> A --> B --> C --> D --> E --> E1
  E1 -->|Stakeholders| V1 --> V1_steps --> Q
  E1 -->|Phase-specific| V2 --> V2_steps --> V2_path --> Q
  E1 -->|LOA| V3 --> V3_steps --> Q
  E1 -->|Transactional| V4 --> V4_steps --> Q
  D --> W --> W_steps --> Q
  Q --> Q_checks --> G
  G -->|Yes| G_yes --> Outcome --> End
  G -->|No| G_no --> D




```
