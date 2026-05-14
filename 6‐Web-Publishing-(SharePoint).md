# 6. Creating an MD Student News SharePoint post

## 6.1 Creating a news post

1. Log in to SharePoint.
2. Go to the MD Student News SharePoint site: <https://indiana.sharepoint.com/sites/MedNet-MDSN>.
3. On the main page, select **+ New**.
4. Select **News post**.
5. Choose the **Blank** template.
6. Select **Create post**.

## 6.2 Entering content

1. Add a clear, sentence-case title.
   - Do not use punctuation such as colons, semicolons or dashes.
   - Include the deadline, when applicable.
   - Make the main call to action clear.

>[!Note] 
> **Example:** Apply by April 16 for orthopaedic scholarship

2. Set the author to **mdsnews@iu.edu** or **IUSM MD Student News**, unless the submitter is in the system.

3. Before adding body text:
   - Under **Overlap**, select **Fade**.
   - Disable **Comments**.
   - Turn off **You may also be interested in**.

4. Paste the article text from a plain text editor using **Control + Shift + V** to paste without formatting.

5. Make sure body text is set to **Normal**.

6. Set line spacing to **1.6**.
   - Use **Remove space before** and **Remove space after**.
   - Use **1.2 spacing** for bullet points, if needed.

7. Format section headers as **Heading 4, bold**.

8. End the article with the main CTA in **Heading 2**, bold, 28-point font and centered.

>[!Note}
> **Example:** Apply Now

9. Edit further in SharePoint as needed if the content was not fully edited before pasting.

## 6.3 Images, metadata and scheduling

1. Add a 16:9 banner image.
   - Use **Set focal point** to control how the image displays.
   - Under **Properties > Accessibility**, add alt text describing the image.

2. Open **Page details**.

3. Add a thumbnail image.
   - Use a 6:4 version of the banner image when possible.

4. Select the relevant class years or audience.
   - This step is required for the post to publish on the main page.

5. Under **Properties**, enter a short, clear page name in the **Name** field.
   - Add the year for recurring items.

>[!Note]
> **Example:** `ortho-2026-scholarship.aspx`

6. Under **Scheduling**, set **Publish at this time**.
   - This is usually 5 p.m. on the Monday of the newsletter release.
   - Click the checkmark to save the scheduled time.

7. Select **Save & Close**.

8. Copy the URL and add it to the Editorial Calendar.
   - Refer to **Section 10.2.1 of the Appendix** for the required information.

## 6.4 Adding the return button

1. After the text box, click the red plus sign and add a **Button**.

2. Use the following button settings:
   - **Label:** Back to MD Student News
   - **Link:** <https://indiana.sharepoint.com/sites/MedNet-MDSN>
   - **Alignment:** Centered

## 6.5 Final review

Before publishing or scheduling, check the post in **Preview** mode on desktop and mobile.

### Pre-publish checklist

- [ ] Title and author are correct.
- [ ] Content is accurate.
- [ ] Body text is set to **Normal**.
- [ ] Line spacing is **1.6**.
- [ ] Section headers are formatted correctly.
- [ ] CTA is formatted correctly.
- [ ] Comments are disabled.
- [ ] **You may also be interested in** is turned off.
- [ ] Banner image and thumbnail image are added.
- [ ] Image alt text is added.
- [ ] Audience/class years are selected.
- [ ] Page name is short and clear.
- [ ] Scheduling is correct.
- [ ] All links work.
- [ ] All links open in a new tab.

> **Note:** If you re-edit an article, check the **Publish Start Date** again. It often resets.

## 6.6 Linking to Smartsheet

1. Copy the article URL.
2. Open Smartsheet.
3. Right-click the **Title/Link** cell.
4. Click **Hyperlink**.
5. Paste the URL.

## 6.7 After publishing

Review the post again after a break. Check for typos and test links again. Use AI or Grammarly as needed.

## 6.8 Workflow

```mermaid
flowchart TD

    subgraph S1[6.1 Creating a news post]
        A([Start]) --> B[Log in to SharePoint]
        B --> C[Go to MD Student News SharePoint site]
        C --> D[Select + New]
        D --> E[Select News post]
        E --> F[Choose Blank template]
        F --> G[Select Create post]
    end

    subgraph S2[6.2 Entering content]
        G --> H[Add sentence-case title]
        H --> H1{Does the item have a deadline?}
        H1 -- Yes --> H2[Include deadline and main CTA in title]
        H1 -- No --> H3[Keep title clear and concise]

        H2 --> I[Set author]
        H3 --> I
        I --> I1{Is submitter in the system?}
        I1 -- Yes --> I2[Use submitter as author]
        I1 -- No --> I3[Use mdsnews@iu.edu / IUSM MD Student News]

        I2 --> J[Set Overlap to Fade]
        I3 --> J
        J --> K[Disable Comments]
        K --> L[Turn off You may also be interested in]

        L --> M[Paste content from plain text editor]
        M --> N[Use Control + Shift + V to paste without formatting]
        N --> O[Set body text to Normal]
        O --> P[Set line spacing to 1.6]
        P --> Q[Remove space before and after]

        Q --> R{Does the article include bullets?}
        R -- Yes --> R1[Use 1.2 spacing for bullets if needed]
        R -- No --> S[Format section headers]
        R1 --> S

        S --> T[Use Heading 4, bold for section headers]
        T --> U[Add final CTA]
        U --> V[Format CTA as Heading 2, bold, 28-point font, centered]
    end

    subgraph S3[6.3 Images, metadata and scheduling]
        V --> W[Add 16:9 banner image]
        W --> X[Set focal point]
        X --> Y[Add image alt text under Properties > Accessibility]
        Y --> Z[Open Page details]

        Z --> AA[Add thumbnail image]
        AA --> AB[Use 6:4 version of banner image when possible]
        AB --> AC[Select relevant class years / audience]
        AC --> AD[Enter short, clear page name]

        AD --> AD1{Is this a recurring item?}
        AD1 -- Yes --> AD2[Add year to page name]
        AD1 -- No --> AE[Set scheduling]
        AD2 --> AE

        AE --> AF[Set Publish at this time]
        AF --> AG[Usually 5 p.m. Monday of newsletter release]
        AG --> AH[Click checkmark to save scheduled time]
    end

    subgraph S4[6.4 Adding the return button]
        AH --> AI[Add Back to MD Student News button]
        AI --> AJ[Click red plus sign after text box]
        AJ --> AK[Add Button]
        AK --> AL[Label: Back to MD Student News]
        AL --> AM[Link to MD Student News SharePoint site]
        AM --> AN[Set alignment to Centered]
    end

    subgraph S5[6.5 Final review]
        AN --> AO[Preview post on desktop and mobile]
        AO --> AP[Test all links]
        AP --> AQ{Do all links work and open in a new tab?}
        AQ -- No --> AR[Fix links]
        AR --> AO
        AQ -- Yes --> AS[Run pre-publish checklist]

        AS --> AT{Checklist complete?}
        AT -- No --> AU[Fix missing or incorrect items]
        AU --> AO
        AT -- Yes --> AV[Select Save & Close or Schedule]
    end

    subgraph S6[6.6 Linking to Smartsheet]
        AV --> AW[Copy article URL]
        AW --> AX[Add URL to Editorial Calendar]
        AX --> AY[Right-click Title/Link cell in Smartsheet]
        AY --> AZ[Click Hyperlink]
        AZ --> BA[Paste article URL]
    end

    subgraph S7[6.7 After publishing]
        BA --> BB[Use URL in Salesforce Marketing Cloud newsletter entry]
        BB --> BC[Review post again after a break]
        BC --> BD[Test links and check for typos]
        BD --> BE([Done])
    end
```
