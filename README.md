# SCT_DA_2 — Data Cleaning and Preparation

## 🏢 Internship
**SkillCraft Technology** — Data Analytics Track | Task 2

---

## 📌 Task Overview
Perform data cleaning and preparation on the **Global Superstore dataset** using Python and Pandas in Google Colab.

---

## 🎯 Objectives
- Load the dataset using the Pandas library
- Identify and handle missing values
- Drop duplicate rows
- Convert data types (string columns to date format)
- Export the cleaned data to a new CSV file

---

## 📂 Dataset
- **Name:** Global Superstore Dataset
- **Source:** [Kaggle — Global Superstore](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset)
- **File used:** `Global_Superstore2.csv`

---

## 🛠️ Tools & Technologies
| Tool | Purpose |
|------|---------|
| Python | Programming language |
| Pandas | Data manipulation and cleaning |
| Google Colab | Cloud-based notebook environment |

---

## 🔍 Steps Performed

### 1. Load the Dataset
```python
import pandas as pd
df = pd.read_csv('Global_Superstore2.csv', encoding='latin1')
```

### 2. Explore the Data
```python
print(df.shape)
print(df.head())
print(df.info())
print(df.describe())
```

### 3. Handle Missing Values
```python
print(df.isnull().sum())
df['Postal Code'] = df['Postal Code'].fillna(0)
df = df.dropna(subset=['Order ID', 'Sales'])
```

### 4. Remove Duplicate Rows
```python
print("Duplicates before:", df.duplicated().sum())
df = df.drop_duplicates()
print("Duplicates after:", df.duplicated().sum())
```

### 5. Convert Data Types
```python
df['Order Date'] = pd.to_datetime(df['Order Date'])
df['Ship Date']  = pd.to_datetime(df['Ship Date'])
```

### 6. Export Cleaned Data
```python
df.to_csv('cleaned_global_superstore.csv', index=False)
```

---

## 📁 Repository Structure
```
SCT_DA_2/
│
├── Global_Superstore2.csv          # Original dataset
├── cleaned_global_superstore.csv   # Cleaned output dataset
├── SCT_DA_2_notebook.ipynb         # Google Colab notebook
└── README.md                       # Project documentation
```

---

## ✅ Key Outcomes
- Successfully handled missing values in the `Postal Code` column
- Removed all duplicate records from the dataset
- Converted `Order Date` and `Ship Date` columns from string to datetime format
- Exported a clean, analysis-ready CSV file

---

## 👤 Author
**Internship Program:** SkillCraft Technology
**Track:** Data Analytics
**Task:** 2 of 4
