### **Data Cleaning in Excel (Summary)**

**Purpose:**
Prepare data for analysis by removing or correcting incomplete, incorrect, improperly formatted, duplicated, or irrelevant information.

---

### **Steps**

1. **Load Data**

   * Open CSV files in Excel.
   * Excel recognizes delimiter characters and places each field in separate columns.
   * Adjust column widths to view full data.

2. **Remove Duplicates**

   * Go to **Data → Remove Duplicates**.
   * Select all columns and check “My data has headers.”
   * Excel will remove duplicate rows.

3. **Delete Blank Rows**

   * Use **Home → Find & Select → Go To Special → Blanks**.
   * Excel highlights blank cells, which can then be deleted.

4. **Remove Obvious Errors**

   * Identify incorrect values (e.g., zero cost for sold items).
   * Use **Find & Select → Find** with specific criteria.
   * Select all matching cells and delete the entire row.

5. **Optional Corrections**

   * Use **Find & Replace** to update incorrect values if correct data is known.

---

### **Tips**

* Always check headers when removing duplicates or blanks.
* Clean data ensures accurate analysis and proper visualization.
* Practice with multiple datasets to strengthen Excel data cleaning skills.

---

The rapidly increasing volume and complexity of data are due to 
- growing mobile data traffic, 
- cloud computing traffic, and 
- adoption of technologies including the Internet of Things and Artificial Intelligence. 

Data in its raw form is useless unless it can be cleaned and analyzed to provide information that leads to knowledge and wisdom for actionable intelligence. 
Businesses are quickly discovering that they do not actually want data itself—they want the information and knowledge that comes from data, which they can use to make better decisions.

---

Here’s how you can **check and highlight duplicate rows in Google Sheets**:

---

### **Option 1: Conditional Formatting (Highlight Duplicates)**

1. **Select the range** of cells you want to check for duplicates.
2. Click **Format → Conditional formatting**.
3. Under **Format cells if**, choose **Custom formula is**.
4. Enter the formula (for checking duplicates in column A):

   ```
   =COUNTIF(A:A, A1) > 1
   ```

   * Replace `A:A` with the column you want to check.
   * Replace `A1` with the first cell in your selection.
5. Choose a **highlight color**.
6. Click **Done**.

* All duplicate values in the selected column will now be highlighted.

---

### **Option 2: Using a Formula to Identify Duplicates**

1. Insert a new column next to your data.
2. Enter this formula (for checking column A):

   ```
   =IF(COUNTIF(A:A, A1)>1, "Duplicate", "Unique")
   ```
3. Drag the formula down the column.

* This will label each row as **Duplicate** or **Unique**.

---

### **Option 3: Remove Duplicates**

1. Select the range of rows to check.
2. Click **Data → Data cleanup → Remove duplicates**.
3. In the pop-up, check which columns to compare.
4. Click **Remove duplicates**.

* Google Sheets will remove duplicates and tell you how many were deleted.

---
Here’s a clear, concise summary of how to **find and handle empty cells** in a dataset:

---

### **Finding Empty Cells**

* Empty cells can occur due to:

  * Human error during manual entry.
  * Copying data from other sources.
* The context of the dataset is important to determine how to handle them.

### **Steps to Identify Blanks in Excel or Google Sheets**

1. **Select the entire sheet** (click the top-left corner where row and column headers meet).
2. **Use Conditional Formatting**:

   * Excel: **Home → Conditional Formatting → Highlight Cells Rules → Blanks**
   * Google Sheets: **Format → Conditional formatting → Format cells if… → Is empty**
3. **Choose a fill color** (e.g., green) to highlight blanks.
4. Now all empty cells are visually marked for review.

### **Handling Blank Cells**

* **Fill with a constant value** if appropriate.
* **Infer value from surrounding data** when possible.
* **Go back to the source** to retrieve missing information.
* **Delete rows** if missing data cannot be reasonably filled.

---

Tip: Highlighting blanks first helps you **avoid introducing errors** in calculations or visualizations caused by empty cells.

---

Here’s a clear, concise summary of **data parsing using Text to Columns**:

---

### **Parsing Text into Separate Columns**

**Purpose:** Split a single column containing multiple data elements into separate columns for easier analysis.

**Example:** Column `Product_Description` contains bike details like `Model, Size Color`.

---

### **Workflow in Excel**

1. **Insert blank columns** to the right of the column you want to split.
2. **Highlight the column** to parse (e.g., `Product_Description`).
3. **Use Text to Columns**:

   * Go to **Data → Text to Columns**.
   * Choose the **delimiter** (e.g., comma, space, tab) and click **Apply**.
4. **Rename columns** for clarity:

   * Column M → `Model`
   * Column N → `Size`
   * Column O → `Color`
5. **Repeat parsing** if multiple delimiters exist:

   * First split by comma to separate size.
   * Then split remaining data by space to separate color.

---

**Result:** Each attribute (model, size, color) now has its **own column**, making data easier to analyze, sort, or visualize.

Tip: Always **insert blank columns first** to avoid overwriting existing data when parsing.

---

Here’s a clear and concise summary of **Steps 5 & 6: Removing Extra Spaces and Changing Case in Excel**:

---

### **Step 5: Removing Extra Spaces (TRIM)**

**Purpose:** Ensure data is clean by removing leading, trailing, and extra spaces that can interfere with analysis.

**Workflow:**

1. **Insert helper columns** next to the column to clean (e.g., Country → columns Length and TRIM).
2. **Check character length** using `=LEN(cell)` to find extra spaces.
3. **Remove extra spaces** with `=TRIM(cell)` to clean the data.
4. **Copy and paste values** from the TRIM column back into the original column using **Paste → Paste Values**.
5. **Delete helper columns** (Length and TRIM) after cleaning.

**Result:** All extra spaces are removed, and the column is clean for searching, filtering, or analysis.

---

### **Step 6: Changing Case (UPPER, LOWER, PROPER)**

**Purpose:** Standardize text format for consistency.

**Functions:**

* `=UPPER(cell)` → converts text to **all uppercase**
* `=LOWER(cell)` → converts text to **all lowercase**
* `=PROPER(cell)` → converts text to **proper/sentence case**

**Workflow:**

1. **Insert a new helper column** next to the column to adjust (e.g., LOWER).
2. **Apply the function** to the first cell (e.g., `=LOWER(I2)` for Country).
3. **Copy the formula** down the column to apply to all rows.
4. **Copy and paste values** back into the original column to replace formulas.
5. **Delete the helper column** after conversion.

**Result:** Text is standardized, improving consistency and analysis accuracy.

---

Here’s a **clear and concise summary** of this step:

---

### **Step: Identifying and Correcting Zero Values in Unit Cost and Unit Price**

**Purpose:**
Zero values in Unit Cost or Unit Price are **false data** and can skew analysis. These need to be identified and corrected.

**Workflow:**

1. **Select the columns** containing Unit Cost and Unit Price.
2. **Highlight zero values**:

   * Go to **Conditional Formatting → Highlight Cell Rules → Equal to**.
   * Enter `0` and click **Done**.
   * All cells with a zero value are now highlighted (e.g., O9 and P9).
3. **Correct the errors**:

   * Enter the correct values directly into the highlighted cells (e.g., O9 → $1252, P9 → $769).
4. **Alternative:** If the correct value is unknown, delete the affected rows to maintain dataset integrity.

**Result:** Zero-value errors are fixed, ensuring accurate analysis and visualizations.

---

Here’s a concise summary of **Step 8: Find and Replace in Excel**:

---

### **Step: Find and Replace**

**Purpose:**
To quickly locate and replace data in a worksheet for readability or standardization.

**Workflow:**

1. **Select the column** you want to update (e.g., `Customer_Gender`).
2. **Open Find & Replace**:

   * Go to **Home → Find & Select → Replace**.
3. **Replace values**:

   * Enter the value to find (e.g., `F`) in **Find what**.
   * Enter the replacement value (e.g., `Female`) in **Replace with**.
   * Click **Find All** to highlight matches.
   * Click **Replace All** to update all matches.
4. **Repeat for other values**:

   * Example: Replace `M` with `Male`.
   * Use **Match case** to avoid accidental changes (e.g., turning part of “Female” into “Male”).

**Result:**
All shorthand values (F/M) are replaced with full, readable values (Female/Male) without affecting other text.

---

### **Step 9: Spell Check**

**Purpose:** Ensure text data is spelled correctly so searches and queries aren’t affected.

**Workflow:**

1. Select all columns containing text values.
2. Go to **Review → Spelling**.
3. The **Spelling dialog** will show words not in the dictionary.
4. Actions:

   * **Ignore** for column headers or proper nouns.
   * **Change All** for actual misspellings.
5. Correct all misspelled words as needed.

---

### **Step 10: Remove Formatting**

**Purpose:** Remove unwanted formatting that may interfere with analysis.

**Workflow:**

1. Select the column (e.g., `Age_Group`).
2. Go to **Home → Clear → Clear Formats**.
3. This removes formatting like text alignment, colors, or conditional formatting applied to the cells.

---

### **Step 11: Save Your Work**

**Purpose:** Preserve the cleaned dataset.

**Workflow:**

1. Save the spreadsheet as: **Bike Sales_Prepare_Lab 3.4.7_fixed**.
2. Close Excel.

---


