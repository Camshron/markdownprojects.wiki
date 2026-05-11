## CD Update Notifications

1. You will receive an email stating:

> {{Student Name}} has been issued an AOC in Test Competency. The student has been given 7 days to appeal. You will receive another email based on that outcome.

2. No further action is required until you receive another email.
3. After seven days (and no appeal from the student), you will receive an email stating: 

> {{Student Name}} has not appealed. Please add the intervention plan within 7 days, Otherwise, you will continue to get notifications about this AOC regularly.

4. **Click** Open Request.
5. **Read** the issuer's comments to determine the best intervention plan.
6. **Write** the intervention plan in “Competency Director One Intervention Plan.”

> [!Note]  
> - You can copy and paste into this field.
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
7. **Choose** Decline or Approve


# CD Workflow

```mermaid

flowchart TD
    A([Start: CD receives AOC email]) --> B{Email type?}

    %% CD Update Notifications
    B -->|Initial AOC notification| C["Email states:<br><br>{{Student Name}} has been issued an AOC in Test Competency.<br>The student has been given 7 days to appeal.<br>You will receive another email based on that outcome."]
    C --> D["No action required"]
    D --> E["Wait for outcome email"]

    E --> F{Did student appeal?}
    F -->|Yes| G["Follow appeal outcome process<br><br>No intervention plan submitted yet"]
    F -->|No appeal after 7 days| H["Email states:<br><br>{{Student Name}} has not appealed.<br>Please add the intervention plan within 7 days.<br>Otherwise, you will continue to get notifications regularly."]

    H --> I["Click Open Request"]
    I --> J["Read issuer's comments"]
    J --> K["Determine the best intervention plan"]

    K --> L{How will intervention plan be submitted?}
    L -->|Text is 4,000 characters or fewer| M["Copy and paste or write plan in:<br><br>Competency Director One Intervention Plan"]
    L -->|Text is more than 4,000 characters| N["Create Word document with intervention plan"]
    N --> O["Name file:<br><br>CIP_(student initials)_(Date)<br><br>Example: CIP_JS_1-30-25.docx"]
    O --> P["Upload document using upload link at bottom of page"]

    M --> Q["Enter Expected Completion Date<br><br>Default end date: 30 days"]
    P --> Q

    Q --> R["Enter date assignment was completed"]
    R --> S["Click Submit Update"]
    S --> T([CD Update Notification process complete])

    %% Final Approval
    B -->|Intervention completed notification| U["Email states:<br><br>{{Student Name}} has completed their intervention.<br>Please review the attachment."]
    U --> V["Click Open Request"]
    V --> W["Click Attachment item<br><br>Look for item labeled Attachment with a number to the left and an arrow before it"]
    W --> X["Open the appropriate student attachment"]
    X --> Y["Review student's remediation"]
    Y --> Z["Leave a comment in the comment field"]
    Z --> AA{Decision}
    AA -->|Approve| AB["Choose Approve"]
    AA -->|Decline| AC["Choose Decline"]
    AB --> AD([CD AOC Final Approval process complete])
    AC --> AD






```