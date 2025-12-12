## 9.1 Purpose

Publish student-facing events to the LiveWhale Events Calendar.

## 9.2 Scope

All event submissions routed through Outlook and Smartsheet.

## 9.3 Prerequisites

- LiveWhale access  
- Event details: date, time, location, description, contact  
- Branding familiarity  

## 9.4 Required Metadata

- Title  
- Event Type  
- Date & Time  
- Audience  
- Brief Summary  
- Campus  
- Location  
- Details  
- Contact Info  
- Online Event?  
- Cost (if applicable)

## 9.5 Entering an Event

1. Open LiveWhale → Create event.  
2. Complete metadata fields using submission email.  
3. Format description clearly.  
4. Save.  
5. Confirm event displays correctly.

## 9.6 QA Checks

Verify:

- Correct times and dates  
- Accurate locations or links  
- Proper audience  
- Clean grammar  
- Working URLs  

## 9.7 Outcome

Event is published, consistent, and ready for newsletter inclusion.

## 9.8 Workflow

```mermaid
flowchart TD
  Start([Start])
  A[Open LiveWhale and create event]
  B[Complete metadata fields using submission email]
  C[Format description clearly]
  D[Save event]
  E[Confirm event displays correctly]
  F[Perform QA checks]
  F_checks[Verify correct times and dates, accurate locations or links, proper audience, clean grammar, working URLs]
  G{QA pass?}
  G_yes[Publish event and mark ready for newsletter inclusion]
  G_no[Edit event to correct issues]
  H[Outcome: Event is published, consistent, and ready for newsletter inclusion]
  End([End])

  Start --> A --> B --> C --> D --> E --> F --> F_checks --> G
  G -->|Yes| G_yes --> H --> End
  G -->|No| G_no --> D

```