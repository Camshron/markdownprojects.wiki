## Lead Advisor Update Notifications

1. You will receive an email stating:

> {{Student Name}} has been issued an AOC in {{Competencies}}. The student has been given 7 days to appeal. You will receive another email based on that outcome. 

2. No further action is required until you receive an email that an intervention has been created.

3. Once the CD has created an intervention you will receive an email stating:

> An AOC intervention has been assigned to {{Student Name}}. 
> Please return to this email when the intervention is complete and fill out the Intervention Completion Date and any comments. If you have not > responded, a similar email will be sent to you on the expected completion date. 

4. You may find the student’s assignment from the Competency Director included as an attachment at the bottom of notification that is sent after the Competency Director assigns it.

5. **Click** Open Request. 

6. **Verify** that the student has completed their assignment.

7. **Leave** comments.

8. **Add** the student's intervention work to the attachment field.
    - Suggested naming convention for the file.
    - The suggested file name is short for Competency Intervention Completion, followed by the student’s initials and the current date.

Ex. ```CompIntComp_JS_1-30-25.docx```

9. **Click** Submit to send it back to the Competency Director.

 
<img width="350" height="220" alt="image" src="https://github.com/user-attachments/assets/0101d617-9eac-459c-8770-ee0a7a299eb6" />

 
<img width="350" height="350" alt="image" src="https://github.com/user-attachments/assets/135a18b9-00be-4e12-a65f-1a77cef7b78c" />

# Lead Advisor Workflow


```mermaid
flowchart TD
    A([Start: Receive AOC email]) --> B["Email states:<br><br>{{Student Name}} has been issued an AOC in {{Competencies}}.<br>The student has been given 7 days to appeal.<br>You will receive another email based on that outcome."]

    B --> C["No further action required"]
    C --> D["Wait until an intervention has been created"]

    D --> E["Receive intervention assignment email"]
    E --> F["Email states:<br><br>An AOC intervention has been assigned to {{Student Name}}.<br>Please return to this email when the intervention is complete and fill out the Intervention Completion Date and any comments.<br>If you have not responded, a similar email will be sent on the expected completion date."]

    F --> G["Review attached student assignment from the Competency Director, if included"]
    G --> H["Click Open Request"]

    H --> I["Verify that the student has completed the assignment"]
    I --> J{"Has the student completed the assignment?"}

    J -->|No| K["Do not submit completion yet<br><br>Follow up with student or wait until assignment is complete"]
    K --> I

    J -->|Yes| L["Leave comments"]
    L --> M["Add the student's intervention work to the attachment field"]

    M --> N["Use suggested file naming convention:<br><br>CompIntComp_(student initials)_(Date)<br><br>Example: CompIntComp_JS_1-30-25.docx"]
    N --> O["Confirm the file name reflects the student's initials and current date"]

    O --> P["Enter Intervention Completion Date"]
    P --> Q["Click Submit"]
    Q --> R([Submitted back to Competency Director])

```