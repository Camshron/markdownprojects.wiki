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
  Start -->|Email received: STUDENT NAME issued an AOC, student has 7 days to appeal| WaitForEmail[Await next email]
  WaitForEmail --> DecisionAppeal{Did the student appeal within 7 days?}
  DecisionAppeal -- Yes -->|Receive email with appeal outcome| AppealOutcome[Review appeal outcome]
  AppealOutcome --> End
  DecisionAppeal -- No -->|After seven days no appeal, add intervention plan within 7 days or notifications continue| OpenRequest1[Open Request]
  OpenRequest1 --> ReadComments[Read issuer comments to determine best intervention plan]
  ReadComments --> EnterPlan[Enter intervention plan in Competency Director field]
  EnterPlan -->|You may copy and paste into the field or add an attachment| UploadOption[Choose paste or upload]
  UploadOption -->|If intervention is more than 4000 characters, save to a Word document and upload| EnterExpectedDate[Enter Expected Completion Date]
  EnterExpectedDate -->|Default end date is 30 days unless changed| EnterCompletedDate[Enter date assignment completed]
  EnterCompletedDate --> Submit[Click Submit Update]
  Submit --> AfterSubmit[System records update and notifications continue as required]
  AfterSubmit -->|You will receive email if student completes intervention| WaitForComplete[Await completion email]
  WaitForComplete -->|Email received: STUDENT NAME completed intervention, please review attachment| OpenRequest2[Open Request]
  OpenRequest2 -->|Open the attachment item listed with its number and arrow| OpenAttachment[Open student attachment]
  OpenAttachment --> ReviewRemediation[Review student's remediation submission]
  ReviewRemediation --> LeaveComment[Leave a comment in the comment field]
  LeaveComment --> ApproveDecline{Choose Approve or Decline}
  ApproveDecline -- Approve --> End
  ApproveDecline -- Decline --> End


```






 

 
