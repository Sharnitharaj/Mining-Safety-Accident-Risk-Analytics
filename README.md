# Mining Safety & Accident Risk Analytics

## 📌 Project Overview

Mining operations involve several occupational hazards that can lead to workplace accidents and injuries. Understanding accident patterns and identifying common risk factors are important for improving workplace safety.

**Mining Safety & Accident Risk Analytics** is a data analytics project that explores historical mining accident records using Python. The project focuses on identifying accident trends, examining injury severity, understanding contributing factors, and discovering patterns across different mining operations.

The analysis aims to convert raw accident records into meaningful insights that can help highlight potential safety concerns and support better decision-making.

## 📂 Dataset Information

The dataset is sourced from the **Mine Safety and Health Administration (MSHA)**, a U.S. government agency that collects and maintains mining accident and injury records.

| Dataset Details | Information |
|---|---|
| Source | U.S. Mine Safety and Health Administration (MSHA) |
| Total Records | 9,000 |
| Total Columns | 25 |
| File Format | CSV |
| Domain | Mining Safety and Occupational Accidents |

### Dataset Files

- **Mining_Safety_Raw_Messy.csv:** Contains raw records with formatting inconsistencies and missing-value variations, intended for data-cleaning practice.
- **Mining_Safety_Optimized.csv:** Contains the corresponding cleaned reference records, used to validate the data-cleaning process.

### Key Dataset Attributes

The dataset contains information related to:

- Mine identification and operator details.
- Coal and metal mining operations.
- Accident dates, years, quarters, and reported times.
- Injury severity and number of injuries.
- Worker experience, occupation, and activities.
- Accident classifications and accident types.
- Injury sources, nature of injuries, and affected body parts.
- Restricted workdays and lost workdays.

## 🎯 Project Objectives

- Analyze mining accident trends across different years and quarters.
- Identify common accident types and classifications.
- Examine injury severity and the number of reported injuries.
- Explore accident patterns across coal and metal mining operations.
- Understand the relationship between worker experience and accident outcomes.
- Identify frequently reported injury sources and affected body parts.
- Generate meaningful insights to highlight potential workplace safety improvements.

## 🛠️ Tools & Technologies

- **Python:** Programming and data analysis.
- **Pandas:** Data cleaning and manipulation.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Jupyter Notebook:** Interactive analysis and documentation.

## 🔍 Expected Analysis

The project will include data cleaning, exploratory data analysis (EDA), statistical summaries, and visualizations to understand accident distributions and injury patterns.

The analysis will focus on identifying significant trends, comparing different mining categories, and examining factors associated with reported accidents and injuries.

## 📊 Expected Outcome

The project aims to provide a better understanding of historical mining accident patterns through data-driven analysis. The findings can help identify frequently reported accident categories, injury trends, and areas that may require greater attention to workplace safety.

## 📁 Project Structure

```text
Mining-Safety-Analytics/
│
├── Dataset/
│   ├── Mining_Safety_Raw_Messy.csv
│   └── Mining_Safety_Optimized.csv
│
├── Notebook/
│   └── Mining_Safety_Analysis.ipynb
│
├── Documentation/
│   └── Mining_Safety_Dataset_Documentation.docx
│
└── README.md
```

## 📚 Data Source

[U.S. Mine Safety and Health Administration (MSHA) - Accident Dataset](https://arlweb.msha.gov/opengovernmentdata/DataSets/Accidents.zip)

## 👩‍💻 Author

**Sharnitha Raj**

## 📝 Note

This project uses historical accident records from U.S. mining operations. The findings are limited to the dataset used and should not be generalized to all mining operations.
