<h1 align="center">Data Cleaning using Pandas</h1>
<p align="center"> In This Task, I have successfully cleaned the "Customer Call List" dataset by performing the following steps:</p>
<p align="center">
<img width="20%" height="150" alt="image" src="https://github.com/user-attachments/assets/0ff54943-1f1b-4044-a6b6-1c41491adeb9"><img width="20%" height="150" src= "https://p.kindpng.com/picc/s/81-811458_jupyter-notebook-logo-hd-png-download.png" alt = "jupyter Notebook"/>
</p>
  
  # 1. Removed Duplicates:
    - Ensured all rows are unique.
      
  # 2. Dropped Unwanted Columns:
    - Removed the Not_Useful_Column.
      
  # 3. Cleaned Text Data:
    - Stripped special characters (like /) from the Last_Name column.
    - Standardized Paying Customer and Do_Not_Contact entries, converting inconsistent values (e.g., 'Y', 'N') to a uniform 'Yes'/'No' format.
   
  # 4. Handled Empty Cells:
    - Dropped rows where Do_Not_Contact information was missing to maintain data integrity.
      
  # 5. Standardized Data Formats:
    - Cleaned the Phone_Number column by removing non-numeric characters, leaving only the digits.
    - The cleaned data has been saved to Cleaned_Customer_Call_List.csv.

# To efficiently clean data in a Jupyter Notebook using pandas, I follow this structured workflow.

# 1. Data Exploration
- Before modifying anything, always assess the state of the data to identify what needs fixing.
- Check the structure: df.info() reveals data types and null counts.
- Inspect sample data: df.head() or df.describe() helps spot formatting issues and outliers.
- Check for duplicates: df.duplicated().sum() confirms if you have repeating rows.

# 2. Handling Missing Data (Empty Cells)
- You have two main paths, depending on the importance of the column:
- Drop rows: If the missing information is critical
  - (e.g., Do_Not_Contact status), use: df.dropna(subset=['Column_Name'], inplace=True).
- Fill missing values: For non-critical data, you can fill blanks with a placeholder (like "Unknown") or a statistic: df['Column'].fillna('Unknown', inplace=True).

# 3. Correcting Data Types & Formatting
- Inconsistent formatting (like phone numbers with different symbols or mixed text labels) causes analysis errors.
- Standardize Strings: Use .str.strip() to remove whitespace or .str.replace() with Regex to remove special characters:
  - Example: df['Phone'] = df['Phone'].str.replace(r'[^0-9]', '', regex=True)
- Fix Categories: Ensure columns like "Yes/No" don't contain mixed values (e.g., 'Y', 'Yes', 'n').
  - Example: df['Column'].replace({'Y': 'Yes', 'N': 'No'}, inplace=True)

# 4. Removing Unwanted Data
- Drop unnecessary columns: If a column provides no value for your analysis, df.drop(columns=['Unnecessary_Col'], inplace=True).
- Remove Duplicates: Ensure your dataset is unique: df.drop_duplicates(inplace=True).

# 5. Managing Outliers
- Identify values that fall outside expected ranges
  - (e.g., a person's age listed as 200).
- Filter out outliers: You can define a range and keep only the valid data: df = df[(df['Age'] > 0) & (df['Age'] < 100)].

# Links
1. Cleaned Data (after Cleaning Data):
- (https://github.com/ModassirQuaisar/Data-cleaning-using-pandas/blob/master/Cleaned_Customer_Call_List.csv)

2. Raw Data (Before Cleaning Data):
- (https://github.com/ModassirQuaisar/Data-cleaning-using-pandas/blob/master/Customer%20Call%20List.xlsx)

3. Jupyter Notebook (Cleaning Execution Workflow)
- (https://github.com/ModassirQuaisar/Data-cleaning-using-pandas/blob/master/Data%20Cleaning%20with%20Pandas.ipynb)
