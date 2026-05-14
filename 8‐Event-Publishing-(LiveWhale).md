## 8.1 Required Metadata

| Field | Description |
|---|---|
| Title | Name of the event |
| Event Type | Category or format of the event |
| Date & Time | Event date and start/end time |
| Audience | Intended audience |
| Brief Summary | Short description of the event |
| Campus | Associated campus |
| Location | Physical location or venue |
| Details | Additional event information |
| Contact Info | Event contact name, email, or phone |
| Online Event? | Indicates whether the event is virtual |
| Cost | Required only if applicable |

## 8.2 Entering an Event

1. Open LiveWhale → Create event.  
2. Complete metadata fields using submission email.  
3. Format description clearly.  
4. Save.  
5. Confirm event displays correctly.

## 8.3 QA Checks

Verify:

- [ ] Correct times and dates  
- [ ] Accurate locations or links  
- [ ] Proper audience  
- [ ] Clean grammar  
- [ ] Working URLs  

## 8.4 Workflow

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