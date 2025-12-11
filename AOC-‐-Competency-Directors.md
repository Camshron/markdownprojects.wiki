## CD Update Notifications

1. You will receive an email stating:

> {{Student Name}} has been issued an AOC in Test Competency. The student has been given 7 days to appeal. You will receive another email based on > that outcome.

2. No further action is required until you receive another email.
3. After seven days (and no appeal from the student), you will receive an email stating: 

> {{Student Name}} has not appealed. Please add the intervention plan within 7 days, Otherwise, you will continue to get notifications about this > AOC regularly.

4. **Click** Open Request.
5. **Read** the issuer's comments to determine the best intervention plan.
6. **Write** the intervention plan in “Competency Director One Intervention Plan.”

> [!Note]  
> - You can copy and paste into this field.
> - If the student has more than one AOC, you will see "Competency Director Two or Three Intervention Plan."
> - If you prefer not to copy and paste into the comments field, you can add an attachment.
> - If your intervention contains more than 4000 characters, it will be cut off.  So, add your intervention to a word document then upload it using the upload link at the bottom of the page.

7. File name format: ```CIP_(student initials)_(Date)```
    - The suggested file name is short for the Competency Intervention plan followed by the student’s initials and the current date.

Ex. ```CIP_JS_1-30-25.docx```

8. **Enter** the Expected Completion Date.
   - This is the date the student is expected to complete the assigned remediation.
        - The default end date is 30 days.
9. **Enter** the date that you completed the assignment. 
10. **Click** Submit Update.

<img width="350" height="150" alt="image" src="https://github.com/user-attachments/assets/479c30b1-122b-4fb0-8f85-f46d206e8f26" />
 


<img width="350" height="150" alt="image" src="https://github.com/user-attachments/assets/c8d0dfe3-f5fb-4e8b-a9cf-77af66bf12c4" />
 


<img width="225" height="65" alt="image" src="https://github.com/user-attachments/assets/ae8a380d-b71e-4573-85ed-b5176dd1d10b" />

 
## CD AOC Final Approval
1. You will receive an email that says:

> {{Student Name}} has completed their intervention please review the attachment.

2. **Click** 
    - Open Request
    - The item that says “Attachment” with a number to the left and an arrow before that.
    - To open the appropriate attachment from the student.
5. **Review** the student's remediation. 
6. **Leave** a Comment in the comment field.
7. **Choose** Decline or Approve.


### Workflow
```mermaid
   flowchart TD
  %% Header styling (GitHub-compatible)
  classDef header fill=#eee,stroke=#666,stroke-width=1px;

  Start((Start))
  End((End))

  %% Header row
  H_NOTIF[== CD Update Notifications ==]
  H_FINAL[== CD AOC Final Approval ==]
  class H_NOTIF,H_FINAL header

  %% Place headers above subgraphs (layout aid)
  H_NOTIF --> NOTIF
  H_FINAL --> FINAL

  %% Subgraph: Notifications / Intervention creation
  subgraph NOTIF[" "]
    direction TB
    N_E1[You receive email: "{{Student Name}} has been issued an AOC in Test Competency. Student has 7 days to appeal. You will receive another email based on that outcome."]
    N_WAIT{Has the student appealed within 7 days?}
    N_E2[After 7 days (no appeal) you receive email: "{{Student Name}} has not appealed. Please add the intervention plan within 7 days or you'll continue to get notifications." ]

    N_E1 --> N_WAIT
    N_WAIT -->|Yes (appeal)| N_APPEAL[Wait for appeal outcome — follow separate appeal process]
    N_WAIT -->|No (no appeal)| N_E2

    %% Intervention creation steps
    N_E2 --> N_OPEN[Click "Open Request"]
    N_OPEN --> N_READ[Read issuer's comments to determine best intervention plan]
    N_READ --> N_WRITE[Write intervention in "Competency Director One Intervention Plan"]
    N_WRITE --> N_OPTIONS{How to add intervention?}
    N_OPTIONS -->|Copy/paste into field| N_COPY[Paste intervention into comments field]
    N_OPTIONS -->|Attach file instead| N_ATTACH[Upload attachment using upload link]

    %% Character limit note
    N_NOTE[Note: Intervention field max 4000 chars — if longer, save to Word doc and upload. File name format: CIP_(student initials)_(Date) e.g. CIP_JS_1-30-25.docx]
    N_COPY --> N_DATE
    N_ATTACH --> N_DATE
    N_COPY --> N_NOTE
    N_ATTACH --> N_NOTE

    N_DATE[Enter Expected Completion Date (default 30 days)]
    N_COMPLETE_DATE[Enter date you completed the assignment]
    N_SUBMIT[Click "Submit Update"]

    N_DATE --> N_COMPLETE_DATE --> N_SUBMIT --> N_END[No further action until next email]
    N_END --> End
  end

  %% Subgraph: Final approval flow (student completed remediation)
  subgraph FINAL[" "]
    direction TB
    F_EMAIL[You receive email: "{{Student Name}} has completed their intervention — please review the attachment."]
    F_OPEN_REQ[Click "Open Request"]
    F_OPEN_ATTACH[Click the "Attachment" item (number + arrow) to open student attachment]
    F_REVIEW[Review student's remediation (attachment)]
    F_COMMENT[Leave a comment in the comment field]
    F_DECIDE{Approve or Decline?}
    F_APPROVE[Choose "Approve" → record approval]
    F_DECLINE[Choose "Decline" → leave reason / required next steps]

    F_EMAIL --> F_OPEN_REQ --> F_OPEN_ATTACH --> F_REVIEW --> F_COMMENT --> F_DECIDE
    F_DECIDE -->|Approve| F_APPROVE --> F_DONE[Finish — notify as appropriate] --> End
    F_DECIDE -->|Decline| F_DECLINE --> F_DONE2[Provide comment/next steps — may trigger more remediation] --> End
  end

  %% Optional connection: after Submit Update, system may later send Final Approval ema



```






 

 
