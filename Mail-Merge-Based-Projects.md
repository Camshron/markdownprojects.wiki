## Purpose
To share tips on various Microsoft Office-based products.
## Responsibilities
Curriculum Data Coordinator



## Definitions
**Concatenate** – Formula that combines fields in Excel.

**Delimited** – Uses special characters to tell Excel where to split values into two or more columns.

**Mail Merge** –  the automatic addition of names and addresses from a database to letters and and envelopes to facilitate sending mail, especially advertising, to many addresses.

**Text-to-Columns** – Separates the text in one column to many columns.

### Tutorials
This group is a list of projects you may be asked to do. Part 1 (below), while not a project, is an important skill that will help you organize the projects.

#### Moving Data into Separate Cells in Excel (known as Text to Columns) 
1. Sometimes, when you receive an Excel sheet with a list of names on it, you may need to pull the names apart into First, Middle, and Last names. Read on to learn how to do this.
2. Insert about 3 or 4 blank rows between the name and the next column over.
3. Highlight the row that you want to separate.
4. Click the Data tab.
5. Click Text to Columns
6. Select Delimited (Default)
7. Click Next
8. Select the appropriate delimiters. In the case shown above, you would just need to select the space.
9. Click next and then select either General Data format or Text.
10. Click Finish and now you will have two separate columns.
11. Be sure to label the new columns.
12. Delete any empty columns if you have any.
 

#### Mail Merge for Labels 
This is useful if you are going to create address labels or name labels that will go on an object to identify whose items they are.
1.	Create a list of names in Excel.
a.	Create columns.
•	Examples
•	Name
•	Title
•	Department
2.	Click Save As and close the sheet.
3.	It is quite possible that you will receive a sheet of all the names you need to print so you will just need to create the extra columns as required to be on the name badge.
4.	Open a Word Document
5.	Click the Mailing tab.
6.	Click Start Mail Merge
7.	Click Labels
a.	Assuming you are using Avery labels, select Label Vendor Avery US Labels
b.	Select Self Adhesive name badge.
 Figure 6 – Mail-merge options.
8.	Click Select Recipients
a.	Click Use an existing list.
b.	Click OK on the next screen.
9.	Click Insert Merge Field
a.	Add fields that you need and adjust them according to how you want them to look.
 
Figure 7 – Mail-merge field options.
10.	Click Update Labels
a.	You will notice that the other labels will populate.
b.	If you need to make other changes, only edit the first field.
c.	Click Update Labels to see the changes.
11.	Click Finish & Merge
12.	Click Print Documents
13.	Make sure you have added the Avery Labels to the printer before clicking Print.
C.	Creating Name Badges 
1.	Create a list of names in Excel. 
2.	Create columns.
•	Name
•	Title
•	Department
3.	Save As and close the sheet.
i.	It is quite possible that you send someone a sheet of all the names you need to print so you will just need to create the extra columns as required to be on the name badge.
4.	Open a Word Document
a.	Click the Mailing tab.
b.	Click Start Mail Merge
c.	Click Labels
•	Assuming you are using Avery labels, select Label Vendor “Avery US Labels.”
d.	Select Self Adhesive name badge.
 
Figure 8 - Label Option
5.	Click Select Recipients
a.	Click Use an existing list.
b.	Click OK on the next screen.
6.	Click Insert Merge Field
a.	Add fields that you need and adjust them according to how you want them to look.
7.	Example: 
 
Figure 9 - Merge Fields
8.	Click Update Labels
a.	You will notice that the other labels will populate.
b.	If you need to make other changes, only edit the first field.
c.	Click Update Labels to see the changes.
9.	Click Finish & Merge
10.	Click Print Documents
11.	Make sure you have added the Avery Labels to the printer before clicking Print.
D.	Mail Merge for Sending Emails
1.	Open a Word document.
2.	Click the Mailings tab, then click Start Mail Merge
a.	Select Step-by-Step Mail Merge Wizard. 
b.	Select E-Mail Messages, then click Next: Starting Document.
c.	Select Use the current document and type, or copy/paste the body of the email.
d.	Click Next: Select Recipients, then Use an existing list.
e.	Browse to find the Excel list of people to whom you want to send the email.
f.	Select Use an existing list and then browse for the file.
g.	Click Next: Write your message (assuming you have not added the message already).
h.	Enter the message, then add your merge fields.
i.	Click Next: Preview Your Email Message.
j.	Click Complete the Merge.
3.	When you complete the mail merge and send the emails, you will have no indication that anything happened nor will you receive a SENT email in your mailbox, so it is in your best interest to add your name and email address to the list. 
4.	Note: Since you’ve already attained the skills necessary to do this task from the other functions shown in this document, I have removed some of the steps in these processes.
II.	Useful Formulas
A.	Important Things to Know About Formulas
1.	When entering formulas, always enter them in upper case.
2.	When you have new data from a formula, remember not to delete the source data until you have pasted the latest data to another column as a value.
3.	Note that the formula column still has a formula in it even though it shows the updated data.
 
Figure 10 - New column shows new data, but double clicking shows the formula.
4.	Copy the data from the formula field.
5.	Paste the formula field to a third column as a value.
 
Figure  9  - Third row as value.
B.	PROPER Formula 
1.	When you receive a list of names sometimes names will be in all capital letters. This formula changes all the lettering to sentence case.
2.	Write the formula in column C.
3.	=PROPER(B1)  
4.	Now the field is in proper sentence case.
 
Figure 12 - PROPER formula
 
Figure 13 - New field with the correct case.
C.	TRIM Formula
1.	You use the TRIM function in Excel to remove extra spaces from text. It deletes all leading, trailing, and in-between spaces except for a single space character between words. 
2.	You will start writing the Trim formula in column B.
 
Figure 14 - Example of unnecessary blank space.
3.	=TRIM(A2)
 
Figure 15 - TRIM formula
4.	Drag the bottom right corner of the green box down to use the formula on the other names.
5.	Now you have a new name field where there are no extra spaces.
 
Figure 16 - New name field
D.	CONCATENATE Formula
1.	Add a new Empty column to the student list and title it “Full name.”
2.	In the first open cell type =CONCATENATE (A2, “ “, B2, “ “, C2)
•	The quotation marks must have a space between them for there to be spaces in the name.
•	This will combine the names with spaces.
•	Adjust the cell references accordingly if they are not in the exact order shown above.
 
Figure 17 - Excel Concatenate
 
Figure 18 - Result of Concatenate
2.	Go to the bottom right of the cell where you combined the first name, then click and drag it down to the end of the student list.
3.	Now, the formula has filled in the full name of every student. This is a field that you will use for the mail merge process.
4.	Create an additional Blank column and copy the column that you just created.
5.	Paste the information into the new column using Values Only
6.	Once you have those Values only copied over, it should be safe to delete the column where you entered formulas.
•	You will no longer need the formula field.

