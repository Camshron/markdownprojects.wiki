## Purpose

To share tips on various Microsoft Office-based products.

## Responsibilities

Curriculum Data Coordinator

## Definitions

>**Concatenate** – Formula that combines fields in Excel.
>
>**Delimited** – Uses special characters to tell Excel where to split values into two or more columns.
>
>**Mail Merge** –  the automatic addition of names and addresses from a database to letters and and envelopes to facilitate sending mail, especially >advertising, to many addresses.
>
>**Text-to-Columns** – Separates the text in one column to many columns.
>
### Tutorials

This group is a list of projects you may be asked to do. Part 1 (below), while not a project, is an important skill that will help you organize the projects.

#### Moving Data into Separate Cells in Excel (known as Text to Columns) 

1. Prepare your sheet
   - Insert 3–4 blank columns to the right of the name column.
   - Label them First Name, Middle Name, and Last Name.

2. Select your data
   - Highlight the column that contains the full names.

3. Use Text to Columns
   - Go to the **Data** tab.
   - Click **Text to Columns**.
   - Choose **Delimited** (default) and click **Next**.

4. Choose your delimiter
   - Select **Space** (or another delimiter, if applicable).
   - Click **Next**.

5. Set the format and finish
   - Choose **General** or **Text** as the data format.
   - Click **Finish**.

6. Clean up
   - Review and adjust columns as needed.
   - Delete any extra or empty columns.

#### Mail Merge for Labels 

1. Prepare your Excel sheet:
   - List all names and any other details you want on the labels (e.g., Title, Department).
   - Save and close the sheet.

2. Open Word and start mail merge:
   - Go to the **Mailings** tab → **Start Mail Merge → Labels**.
   - Select A**very US Labels → Self-Adhesive Name Badge**.

3. Connect to your Excel list:
   - Click **Select Recipients → Use an Existing List →** choose your Excel file → click OK.

4. Insert and format fields:
   - Click **Insert Merge Field** and add the columns you need. 
   - Adjust formatting on the first label.
   - Click **Update Labels** to apply to all labels.

5. Finish and print:
   - Click **Finish & Merge → Print Documents.**
   - Ensure labels are loaded in your printer.

#### Creating Name Badges

1. Prepare the Excel List
   - Create a new Excel sheet with the following columns:
   **Name | Title | Department**
   - Enter your data.
   - Save and close the file.
   - If you receive a pre-made list of names, add any missing columns needed for the badges.

2. Set Up the Mail Merge in Word
   - Open a new Word document.
   - Go to **Mailings → Start Mail Merge → Labels**.
   - Under Label Vendor, select** Avery US Labels**.
   - Choose **Self-Adhesive Name Badge** and click **OK**.

3. Connect to the Excel List
   - Click **Select Recipients → Use an Existing List**.
   - Choose your Excel file and click **OK** on the next screen.

4. Design the Badge Layout
   - Click **Insert Merge Field** to add fields such as Name, Title, and Department.
   - Arrange and format them as you want them to appear on the badge.
   - Click **Update Labels** to apply your design to all labels.

5. Preview and Print
   - To make edits, adjust only the first badge, then click **Update Labels** again.
   - When ready, go to **Finish & Merge → Print Documents**.
   - Make sure Avery name badge sheets are loaded into the printer before printing.

#### Mail Merge for Sending Emails

1. Open a new or existing Word document.

2. Go to the **Mailings** tab → **Start Mail Merge** → **Step-by-Step Mail Merge Wizard**.

3. Select **E-mail Messages**, then click **Next: Starting Document**.

4. Choose **Use the current document** and enter or paste your email content.

5. Click **Next: Select Recipients**, then select Use an existing list.

6. Browse to and open your Excel contact list.

7. Click **Next: Write Your Message** (if not already done), add your message, and insert merge fields where needed.

8. Click **Next: Preview Your Email Message** to review.

9. Click **Complete the Merge → Electronic Mail** to send.

---
> ⚠️ **Note:** You won’t see sent messages in your Sent Items, so include your own name and email in the list to confirm delivery.
---
---
> ⚠️ **Note:** Since you’ve already attained the skills necessary to do this task from the other functions shown in this document, I have removed some of the steps in these processes.
---

### Useful Formulas

#### Important Things to Know About Formulas

1. When entering formulas, always enter them in upper case.

2. When you have new data from a formula, remember not to delete the source data until you have pasted the latest data to another column as a value.

3. Note that the formula column still has a formula in it even though it shows the updated data.

4. Copy the data from the formula field.

5. Paste the formula field to a third column as a value.
 
#### PROPER Formula 

1. When you receive a list of names sometimes names will be in all capital letters. This formula changes all the lettering to sentence case.

2. Write the formula in column C.

```=PROPER(B1)```
  
4. Now the field is in proper sentence case.
 

#### TRIM Formula

1. You use the TRIM function in Excel to remove extra spaces from text. It deletes all leading, trailing, and in-between spaces except for a single space character between words. 

2. You will start writing the Trim formula in column B.

```=TRIM(A2)```

4. Drag the bottom right corner of the green box down to use the formula on the other names.

5. Now you have a new name field where there are no extra spaces.
 

#### CONCATENATE Formula

1. Add a new Empty column to the student list and title it “Full name.”

2. In the first open cell type:
     ```=CONCATENATE (A2, “ “, B2, “ “, C2)```
    - The quotation marks must have a space between them for there to be spaces in the name.
    - This will combine the names with spaces.
    - Adjust the cell references accordingly if they are not in the exact order shown above.

3. Go to the bottom right of the cell where you combined the first name, then click and drag it down to the end of the student list.

4. Now, the formula has filled in the full name of every student. This is a field that you will use for the mail merge process.

5. Create an additional Blank column and copy the column that you just created.

6. Paste the information into the new column using **Values Only.**

7. Once you have those Values only copied over, it should be safe to delete the column where you entered formulas.
   - You will no longer need the formula field.

