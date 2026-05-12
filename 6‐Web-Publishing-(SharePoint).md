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

   **Example:** Apply by April 16 for orthopaedic scholarship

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

   **Example:** Apply Now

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

   **Example:** `ortho-2026-scholarship.aspx`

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
## 6.6 Workflow

```mermaid
flowchart TB
ST([Start])-->S1A

  %% Section 6.1
  subgraph S1["6.1 Creating a News Post"]
    direction TD
    S1A["Log into SharePoint"]
    S1B1["Click + New"]
    S1B2["Select News Post"]
    S1C1["Open Templates panel or category"]
    S1C2["Select Blank template"]
    S1D["Click Create Post"]
  end

  %% Section 6.2
  subgraph S2["6.2 Entering Content"]
    direction TD
    S2A["Add clear title (no punctuation like : ; –)"]
    S2B["Set author to mdsnews@iu.edu"]
    S2C["Paste content (format-minimized)"]
    S2D["Disable comments"]
  end

  %% Section 6.3
  subgraph S3["6.3 Metadata / Scheduling"]
    direction TD
    S3A["Open Page details"]
    S3B["Select relevant class years"]
    S3C["Save & Close"]
    S3D["Copy URL and add to Editorial Calendar"]
  end

  %% Section 6.4
  subgraph S4["6.4 Final Review"]
    direction TD
    S4A["Check title and author"]
    S4B["Verify content accuracy"]
    S4C["Test all links"]
    S4D["Ensure comments are off"]
    S4E["Confirm scheduling is correct"]
  end

  %% Section 6.5
  subgraph S5["6.5 Linking to Smartsheet"]
    direction TD
    S5A["Copy article URL"]
    S5B["Right-click Title/Link cell"]
    S5C["Select Hyperlink"]
    S5D["Paste URL"]
  end

    S5D --> En([End])

  %% Flow connections
  S1A --> S1B1 --> S1B2 --> S1C1 --> S1C2 --> S1D --> S2A
  S2A --> S2B --> S2C --> S2D --> S3A
  S3A --> S3B --> S3C --> S3D --> S4A
  S4A --> S4B --> S4C --> S4D --> S4E --> S5A
  S5A --> S5B --> S5C --> S5D


```
