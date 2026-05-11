## Appealing an AOC

1. You will receive an email stating:

> “You have been issued an area of concern in Test Competency. The individual who issued this AOC should have discussed it with you before this AOC was issued.”

> “If you would like to appeal this Area of Concern, please click Open Request, and enter your reasoning. If you have not appealed in 7 days, the AOC will move forward.”

<img width="325" height="150" alt="image" src="https://github.com/user-attachments/assets/db302bcb-0758-4d4f-b7d1-e7b2413f1309" />


2. Click Open Request.

3. Review the information provided.

4. Decide if you are appealing the AOC:
   - If yes, enter your reason for the appeal, then click Submit.
   - If No, click Submit. 

<img width="250" height="150" alt="image" src="https://github.com/user-attachments/assets/7857a48e-68f0-43b4-886d-1999961de96e" />


5. If you do not submit an appeal within 7 days or click No, a Competency Director will review the AOC and create the intervention plan.

6. You will receive a copy of the AOC with the intervention plan.

# Student Workflow

```mermaid
flowchart TD
    A([Start: Receive AOC email]) --> B["Email states:<br><br>You have been issued an area of concern in Test Competency.<br>The individual who issued this AOC should have discussed it with you before this AOC was issued."]

    B --> C["Email also states:<br><br>If you would like to appeal this Area of Concern, click Open Request and enter your reasoning.<br>If you have not appealed in 7 days, the AOC will move forward."]

    C --> D["Click Open Request"]
    D --> E["Review the information provided"]
    E --> F{"Are you appealing the AOC?"}

    F -->|Yes| G["Enter reason for the appeal"]
    G --> H["Click Submit"]
    H --> I([Appeal submitted])

    F -->|No| J["Click Submit"]
    J --> K["AOC moves forward"]

    C --> L{"No appeal submitted within 7 days?"}
    L -->|Yes| K
    L -->|No| D

    K --> M["Competency Director reviews the AOC"]
    M --> N["Competency Director creates the intervention plan"]
    N --> O["Student receives a copy of the AOC with the intervention plan"]
    O --> P([Process complete])

```