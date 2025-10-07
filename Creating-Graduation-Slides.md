## Formatting Excel Sheet

1. Events Manager Cathi Wineland will put the student list in 0365-[SEC-E] IU-MSE-Graduate Recognition Teams Space. 

2. Students may not wish to have their picture or residency shown so the events manager will color code those exceptions accordingly (with distinct colors). 

3. You will need to modify this list. 

4. Combine First, Last, and Middle name cells (concatenate cells using a formula). 

   - See Part B Excel: Merging Cells: Concatenation 

5. Add an MD column where each cell will contain “, MD.” 

6. If they are a DO, you can change that later. 

7. Convert all text to Benton Sans 

---
> ⚠️**Note:**  Benton Sans is a font that is an approved font for IU Branding 
---

8. Save the updated list with a separate name so we have an original document to refer to if you make a mistake. 

The next step requires a mail merge so you will be moving on to Microsoft Word.

## Merging Cells in Excel using Concatenation.

1. Add a new Empty column to the student list and title it **Full name.** 

2. In the first open cell type ```=CONCATENATE (A2, “ “, B2, “ “, C2)``` 
   - The quotation marks must have a space between them for there to be spaces in the name. 
   - This will combine the names with spaces. 
   - Adjust the cell references accordingly if they are not in the exact order shown above. 

3. Go to the bottom right of the cell where you combined the first name, then click and drag it down to the end of the student list. 

4. The student’s full name is now in the full name field. 

5. Create an additional Blank column and copy the column that you just created. 

6. Paste the information into the new column using **values only**. 

7. Once you have those **Values Only** copied over, it should be safe to delete the column where you entered formulas. 
   - You will not need formula fields going forward.  
   - You could also concatenate the degree into their first name field, with a comma separating the name from the degree so that it is all just one extensive line. 

8. If There is already a Word Document with the list of students in it, you may be able to skip this step. 

## Merging Data from Excel to Word 

 1. Click on the **mailings** tab in Word. 

2. Click **Select Recipients.** 

3. Select the file you will use. 

4. Click Insert Merge Fields 

   - First Line: Combined name and Degree awarded. 
   - Second Line: Program name 
   - Third Line: Institution Name 
   - Fourth Line: Program City and Program State (separated by a comma) 
   - Repeat steps b through d. for a second residency (even if they do not have one). 
   - Last Line: Honorary 
--- 
> ⚠️**Note:** the names of the fields may change, depending on who works on the Excel sheet 
---
5. Click on the home tab. 

6. Change the First line to Heading one, change the font to Benton Sans, change the font color to black, and make it bold. 
 
7. Change the Second line to Heading two, the font to Benton Sans, and the color to black. 
  
8. Change the third line to Heading three, the font to Benton Sans, and the color to black. 
 
9. Change the last line to Heading four, the font to Benton sans, and the color to black, then italicize it. 

10. Left align all fields. 

11. Go back to the mailings tab. 

   - Click Check for Errors 
   - Select Finish merge but pause when there is an error. 
   - This will create many individual records but, that is ok. 
   - Save the document. 

---
> ⚠️**Note:** See the document titled [Creating Name Badges](https://indiana-my.sharepoint.com/:w:/g/personal/joelsmit_iu_edu/EUCEd-utt1RDlSLBgpJKbeUBPJ2YVJxkyejaYjrcWQu0Ug?e=NNfF4z) for extra help on doing Mail Merges
--

## Word - Outline Mode

1. Click on the View tab in Word. 

2. Click Outline under the Views section. 

3. Keep the Name line as is. 

4. Tab the Residency once 

5. Tab the Location twice 

6. Tab City/State twice 

7. You must do steps 3-6 for every record. 

8. If you tab too many times press shift-tab 
