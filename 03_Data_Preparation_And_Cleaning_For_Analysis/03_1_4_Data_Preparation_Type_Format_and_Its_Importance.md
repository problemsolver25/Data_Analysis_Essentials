### **Data Preparation and Its Importance**

- Data preparation can take **50–80% of analysis time**.
- Data often comes from **diverse sources** and may be **incompatible** or need **conversion** for analysis.
- Correct **data types** are essential for accurate calculations and comparisons.

### **Common Data Types**

- **String**: Text, symbols, letters, numbers not used in computation; includes whitespace.
- **Integer**: Whole numbers (positive or negative); used for ordering or ranking.
- **Floating Point**: Numbers with decimals; used in statistical analysis.
- **Date and Time**: Records when an observation occurred; formats vary widely.
- **Boolean**: True/False values for binary conditions.

### **Data Format Considerations**

- Same type of data may be **formatted differently** across datasets (e.g., British vs. American English spelling).
- **Date and time formats** must often be standardized for meaningful analysis:

  - **ISO 8601**: `YYYY-MM-DDThh:mm:ss+|-ss:mm` → e.g., `2023-01-20T15:20:09`
  - **RFC 1123**: `DAY DD-MON-YYYY hh:mm:ss GMT|UT` → e.g., `Fri 20 Jan 2023 20:20:27 GMT`
  - **American**: `MM/DD/YYYY hh:mm:ss AM|PM` → e.g., `01/20/2023 3:20:09 PM`

💡 **Tips for Analysts**

- Always **standardize formats** before analysis.
- Ensure **data types match the intended computation or visualization**.
- Pay attention to **regional variations** in text, date, and time.
