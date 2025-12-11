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

Start((Start))
End((End))

%% Header nodes
H_NOTIF[== CD Update Notifications ==]
H_FINAL[== CD AOC Final Approval ==]

%% ==========================
%% CD UPDATE NOTIFICATIONS
%% ==========================
subgraph NOTIF
  direction TB

  N_E1[Email: "&#123;&#123;Student Name&#125;&#125; has been issued an AOC in Test Competency. Student has 7 days to appeal."]
  N_E1B[No further action is required until you receive another email.]

  N_WAIT{Has the student appealed within 7 days?}

  N_E2[Email: "&#123;&#123;Student Name&#125;&#125; has not appealed. Please add the intervention plan within 7 days."]

  N_OPEN[Click "Open Request"]
  N_READ[Read issuer's comments to determine the best intervention plan]
  N_WRITE[Write the intervention plan in "Competency Director One Intervention Plan"]

  N_OPT{How will you add the intervention?}
  N_COPY[Copy/paste the intervention directly into the field]
  N_ATTACH[Upload a file instead]

  N_NOTE[Note: <br>- Field limit is 4000 chars<br>- If longer, upload a Word file<br>- Filename format: CIP_(initials)_(date)  Example: CIP_JS_1-30-25.docx]

  N_DATE[Enter Expected Completion Date (default 30 days)]
  N_DONE_DATE[Enter the date you completed the assignment]
  N_SUBMIT[Click "Submit Update"]
end

%% Connections for NOTIF
Start --> H_NOTIF
H_NOTIF --> N_E1
N_E1 --> N_E1B --> N_WAIT
N_WAIT -->|Appealed| N_APPEAL[Await appeal outcome] --> End
N_WAIT -->|No Appeal| N_E2 --> N_OPEN --> N_READ --> N_WRITE --> N_OPT
N_OPT --> N_COPY --> N_NOTE
N_OPT --> N_ATTACH --> N_NOTE
N_NOTE --> N_DATE --> N_DONE_DATE --> N_SUBMIT

%% ==========================
%% CD AOC FINAL APPROVAL
%% ==========================
subgraph FINAL
  direction TB

  F_EMAIL[Email: "&#123;&#123;Student Name&#125;&#125; has completed intervention — please review the attachment."]
  F_OPEN[Click "Open Request"]
  F_ATTACH[Click the "Attachment" item (number + arrow) to open the appropriate attachment]
  F_REVIEW[Review the student's remediation (attachment)]
  F_COMMENT[Leave a comment in the comment field]
  F_DECIDE{Approve or Decline?}
  F_APPROVE[Choose "Approve"]
  F_DECLINE[Choose "Decline"]
end

%% FINAL Flow
N_SUBMIT --> H_FINAL
H_FINAL --> F_EMAIL --> F_OPEN --> F_ATTACH --> F_REVIEW --> F_COMMENT --> F_DECIDE
F_DECIDE -->|Approve| F_APPROVE --> End
F_DECIDE -->|Decline| F_DECLINE --> End


```






 

 
