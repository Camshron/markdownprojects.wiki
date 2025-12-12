## 5.1 Purpose

Smartsheet is the authoritative planning tool for MD Student News.

## 5.2 Submission Types

- Announcements  
- Career Mentoring Corner  
- Events  
- Events – Main Newsletter  
- Match on My Mind  
- Wellness  

## 5.3 Phase Assignments

- All Phases  
- P1Y1  
- P1Y2  
- Phase 2  
- Phase 3  

## 5.4 Entering New Items

1. Add title.  
2. Select submission type.  
3. Assign phase.  
4. Select campus.  
5. Add contact.  
6. Set publication date.

## 5.5 Linking SharePoint Articles

1. Right-click cell.
2. Select Hyperlink.
3. Paste URL.

## 5.6 Repeat Submissions

1. Add repeat date  
2. Copy submission into future Outlook folder  
3. Create future calendar entry  

## 5.7 Event Tracking

Use Date and Event Date fields appropriately.

## 5.8 Status Text

- Pending Entry  
- On Events  
- On SharePoint  
- On Sitecore  
- On Hold  

## 5.9 Sharing Editorial Budget

See [Releasing the Editorial Calendar](https://github.com/Camshron/markdownprojects/wiki/Sharing-the-Editorial-Calendar) for details

> [!Note] 
> **Example:** December 2025 Report

2. Click the paper symbol on the right that shows an arrow pointing up.
3. Switch Read Only-Full to: ON
4. Set access to “Anyone with link”.  
5. Copy the "Anyone can view this report online at:" link.
6. Post in Teams with dates and link.


## 5.10 Outcome

Ensures clear planning, accurate publication, and stakeholder communication.

## 5.11 Workflow

```mermaid
  
  flowchart TD
  Start([Start])
  Enter[Enter new item]
  Title[Add title]
  Type[Select submission type]
  Phase[Assign phase]
  Campus[Select campus]
  Contact[Add contact]
  PubDate[Set publication date]

  LinkSharePoint[Link SharePoint article]
  RC[Right click cell]
  Hyperlink[Select Hyperlink]
  Paste[Paste URL]

  RepeatDecision{Repeat submission?}
  AddRepeat[Add repeat date]
  CopyFuture[Copy submission into future Outlook folder]
  CreateCal[Create future calendar entry]

  EventTracking[Event tracking]
  UseDate[Use Date and Event Date fields appropriately]

  StatusUpdate[Update status text]
  Statuses[Statuses - Pending Entry, On Events, On SharePoint, On Sitecore, On Hold]

  ShareBudget[Share editorial budget]
  SB1[Open report and click paper symbol]
  SB2[Switch Read Only Full to ON and set access to Anyone with link]
  SB3[Copy shareable link]
  SB4[Post in Teams with dates and link]

  Outcome[Outcome - clear planning, accurate publication, stakeholder communication]
  End([End])

  Start --> Enter --> Title --> Type --> Phase --> Campus --> Contact --> PubDate --> LinkSharePoint
  LinkSharePoint --> RC --> Hyperlink --> Paste --> RepeatDecision
  RepeatDecision -->|Yes| AddRepeat --> CopyFuture --> CreateCal --> EventTracking
  RepeatDecision -->|No| EventTracking
  EventTracking --> UseDate --> StatusUpdate --> Statuses --> ShareBudget
  ShareBudget --> SB1 --> SB2 --> SB3 --> SB4 --> Outcome --> End


```