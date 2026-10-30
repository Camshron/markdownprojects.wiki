## 3.1 Prerequisites

- Salesforce access and compliance training  
- Access to publication lists and data extensions  
- Access to Smartsheet and Outlook  

## 3.2 Where Newsletters are Stored in Saleforce

```
Email Studio
└── Content
    └── Folder named by date (YYYY-MM-DD)
```

## 3.3 Editing Newsletter Draft

1. **Open** newsletter draft.
2. **Insert** content from editorial calendar.
   - Content should only be copied from a plain text editor, then pasted with control-shift-v
3. **Ensure** formatting consistency.
4. Make sure that the font type is Arial and the size is 16 for all body text.
5. Images should be 1x1(150px by 150 px).
   - Add URL to images
6. **Make sure** URL in CTA matches URL in image. 
7. **Save** changes frequently.

## 3.4 Stakeholders Version

### Data Extensions

### Publication List

MD Student News Stakeholders

### Procedure

- **Use** Transactional template  
   - T-Medical Student Education - IU School of Medicine (mdsnews)
- **Insert** all content  
- **Schedule** for Monday at 5:30 PM ET  

## 3.5 Phase-Specific Versions

### Data Extension Paths

```
└─IN-MED
    └─MD Student News Events
       └─AY 2025-2026  
          |P1Y1_Class of 2030
          |P1Y2_Class of 2029
          |P2_Class of 2028
          |P3_Class of 2027
           

```


### Procedure

1. **Open** stakeholder version  
2. **Remove** unrelated items  
3. **Apply** Commercial template 
   - C-Medical Student Education - IU School of Medicine (mdsnews)
4. **Select** correct Data Extension  
5. **Schedule** at 5:30 PM ET  

## 3.6 Weekly Events Newsletter

1. **Send** Tuesdays at 3:00 PM ET  
2. **Use** Commercial template
   - C-Medical Student Education - IU School of Medicine (mdsnews)  
3. **Publication List: Student Events  

## 3.7 Pre-Delivery Review

**Checklist includes:**
- [ ] Correct template  
- [ ] Correct publication list  
- [ ] Working links  
- [ ] No missing content  
- [ ] Listed dates are correct
- [ ] Correct spelling & grammar

## 3.8 Outcome

Ensures MD Student News is accurate, segmented correctly, and delivered on schedule.

## 3.9 Workflow

```mermaid

flowchart TD
  Start([Start])
  A[Open newsletter draft]
  B[Add editorial calendar content]
  C[Check formatting]
  D[Save regularly]
  E[Create newsletter versions]
  E1{Which version?}

  V1[Stakeholders]
  V1_steps[Commercial template<br/>All content<br/>Send Mon 5:30 pm ET<br/>Stakeholder data extensions]

  V2[Phase-specific]
  V2_steps[Copy stakeholder version<br/>Remove unrelated items<br/>Select phase data extension<br/>Send 5:30 pm ET]

  W[Weekly Events Newsletter]
  W_steps[Send Tue 3 pm ET<br/>Commercial template<br/>Student Events publication list]

  Q[Pre-delivery review]
  Q_checks[Template<br/>Publication list<br/>Links<br/>Content<br/>Dates<br/>Spelling & grammar]

  G{Checks pass?}
  G_yes[Publish & send]
  G_no[Fix issues & recheck]

  Outcome[Accurate, segmented & on-time delivery]
  End([End])

Start --> A --> B --> C --> D --> E --> E1
  E1 -->|Stakeholders| V1 --> V1_steps --> Q
  E1 -->|Phase-specific| V2 --> V2_steps --> V2_path --> Q
  D --> W --> W_steps --> Q
  Q --> Q_checks --> G
  G -->|Yes| G_yes --> Outcome --> End
  G -->|No| G_no --> D

```
