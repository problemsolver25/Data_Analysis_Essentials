
### **3.5 Preparing and Cleaning Data for Analysis – Summary**

**1. Sources of Data**

* Analysts gather data to answer specific business questions.
* **Static data:** Collected and stored before analysis.
* **Streaming data:** Analyzed as it is received in real-time.
* Focus on **relevant data** to ensure valid and reliable analysis.

**2. Structured Data**

* Data stored in **defined fields**, easy to enter, classify, query, and analyze.
* Examples: spreadsheets, relational databases, CSV files, logs, transactional records, sensor readings.
* CSV, JSON, and XML are common formats for sharing structured data across applications.

**3. Unstructured Data**

* Data without predefined organization or fixed schema.
* Examples: photos, audio, video, blogs, PDFs, emails, PowerPoints, web pages, text.
* Sources include **NoSQL databases, data lakes, web scraping, and APIs**.
* Often requires **special processing** before analysis.

**4. Data Preparation**

* Data must be **cleaned, formatted, and integrated** before analysis.
* **ETL (Extract, Transform, Load):** Data is collected, transformed to a usable format, then loaded into a database.
* **ELT (Extract, Load, Transform):** Raw data is first loaded, then transformed on demand; suitable for large unstructured datasets.
* Preparation ensures data is **accurate, complete, and consistent**, enabling effective analysis.

---

1. Three processes must occur before data can be analyzed:
    - *Extracting* - the process of gathering data
    - *Transforming* - the process of conditioning data into a usable form
    - *Loading* - the process of transferring data to a database
    - *Action* is the application of knowledge, but it is not one of the processes used in data preparation.

2. 
    - Transforming data is the process of conditioning data into a usable form. This includes tasks such as sorting data and removing duplicate data. 
    - Collecting data is the process of extracting data. 
    - Creating visual representations of data and presenting the knowledge gained from the data are examples of the final steps that are used in data analysis.

3. Open data is not protected by intellectual property restrictions and can be used and redistributed without legal, technical, or social restrictions.

4. 
    - Web scraping tools are used to automatically extract data from HTML pages. 
    - Typically, web scraping is an automated process which uses a bot or web crawler to find and obtain data. 
    - Specific data is gathered and copied from the web to a database or spreadsheet.

5. Comma-separated values (CSV) files are a plaintext file format in which a row contains a complete record, and a delimiter character separates the individual columns. The other file formats use markup language to define the data.

6. 
    - Unstructured data is not organized in any predefined manner. 
    - It does not easily fit into relational databases, CSV files, or spreadsheets. 
    - Methods to collect unstructured data include retrieving it from NoSQL databases or data lakes, web-scraping content from the internet, and using application program interfaces (APIs).

7. When choosing data for analysis, important considerations include ensuring that the data is relevant to the original business question and that the data is current and updated frequently.