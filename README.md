# ⛏️ Mining Safety & Accident Risk Analytics

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.0+-blue?logo=python&logoColor=white](https://img.shields.io/badge/Python-3.0+-blue?logo=python\&logoColor=white)" />   \<img src="[https://img.shields.io/badge/Pandas-Data%20Analysis-purple?logo=pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple?logo=pandas)" />   \<img src="[https://img.shields.io/badge/Matplotlib-Visualization-orange](https://img.shields.io/badge/Matplotlib-Visualization-orange)" />   \<img src="[https://img.shields.io/badge/Seaborn-Statistical%20Plots-teal](https://img.shields.io/badge/Seaborn-Statistical%20Plots-teal)" />   \<img src="[https://img.shields.io/badge/Status-Completed-success](https://img.shields.io/badge/Status-Completed-success)" /> \</p>

## 📌 Project Overview

**Mining Safety & Accident Risk Analytics** is a Python-based data analysis project that explores **9,000 U.S. mining accident reports** recorded between 2000 and 2026.

The project focuses on identifying accident patterns, understanding injury severity, comparing outcomes across mine types and employee occupations, and analyzing lost workdays.

Through data preprocessing, statistical analysis, and visualizations, this project provides meaningful insights into mining safety and accident risks.

## 🎯 Project Objectives

- 📊 Analyze mining accident trends and patterns.
- 🩹 Understand injury severity and injury outcomes.
- ⛏️ Explore accidents across different mine types.
- 👷 Analyze accident distribution across employee occupations.
- 📅 Examine lost workdays and their impact.
- 📈 Identify the most frequently reported accident types.

## 🛠️ Technologies Used

| Technology      | Purpose                        |
| :-------------- | :----------------------------- |
| 🐍 Python       | Programming language           |
| 🐼 Pandas       | Data manipulation and analysis |
| 🔢 NumPy        | Numerical operations           |
| 📊 Matplotlib   | Data visualization             |
| 🎨 Seaborn      | Statistical visualizations     |
| ☁️ Google Colab | Notebook execution             |

## 📂 Dataset Information

- **Dataset:** U.S. Mining Accident Reports
- **Total Records:** 9,000
- **Original Columns:** 25
- **Final Columns:** 29
- **Time Period:** 2000–2026
- **Unique Document Numbers:** 9,000

📥 **Raw Dataset:** [Mining Safety Analysis - Raw Dataset.csv](./Mining%20Safety%20Analysis%20-%20Raw%20Dataset.csv)

📌 The dataset is sourced from the U.S. Mine Safety and Health Administration (MSHA).

## 🧹 Data Preprocessing

The following preprocessing steps were performed:

- ✅ Standardized category labels.
- ✅ Checked for duplicate records.
- ✅ Preserved missing measurements.
- ✅ Corrected injury status classification.
- ✅ Created four derived columns.
- ✅ Expanded the dataset from 25 to 29 columns.

## 📊 Key Findings & Insights

Here are some important findings from the analysis:

| 📌 Metric                                |                    📈 Result |
| :--------------------------------------- | ---------------------------: |
| Total Accident Reports                   |                    **9,000** |
| Reports with Injuries                    |                    **8,003** |
| Reports with No Injuries                 |                      **997** |
| Total Recorded Injuries                  |                    **8,483** |
| Most Common Severity Category            | **Days Away From Work Only** |
| Reports in Most Common Severity Category |                    **2,898** |
| Most Frequent Accident Type              |         **Struck by... NEC** |
| Reports for Struck by... NEC             |                    **1,010** |
| Reports for Over-exertion NEC            |                    **1,010** |

### ⏳ Lost Workdays Analysis

Among the 7,450 reports with known lost workday measurements:

- **Median Lost Workdays:** 0 days
- **Average Lost Workdays:** 28.84 days

💡 A small number of cases involving long absences increased the average lost workdays.

**Note:** NEC means "Not Elsewhere Classified."

## 📉 Data Visualizations

The notebook contains **16 visualizations** covering different aspects of mining accidents, including:

- 📈 Accident trends over the years.
- 🩹 Injury severity distribution.
- ⛏️ Accidents by mine type.
- 👷 Accidents by occupation.
- ⚠️ Most common accident types.
- ⏳ Lost workdays distribution.
- 📊 Employee experience analysis.
- 🔍 Other accident and injury patterns.

## 🚀 Getting Started

### 📋 Prerequisites

Make sure you have the following installed:

- Python 3
- Google Colab or Jupyter Notebook
- Required Python libraries

### 📦 Install Dependencies

Run the following command in your terminal:

```bash
python -m pip install jupyter "pandas>=2.0" numpy matplotlib "seaborn>=0.13"
```

### ▶️ Run the Project

**Option 1: Google Colab**

1. Open the project notebook using the link below.
2. Select **File → Save a copy in Drive**.
3. Select **Runtime → Run all**.
4. Explore the statistical results and visualizations.

🔗 [**Open Project Notebook in Google Colab**](https://colab.research.google.com/drive/1R-y-ZNaBFGOuzbdZYz8_Py6It4awSuNq?usp=sharing)

**Option 2: Jupyter Notebook**

1. Download the `.ipynb` notebook.
2. Install the required dependencies.
3. Launch Jupyter Notebook.
4. Open the downloaded notebook.
5. Run all cells in sequence.

## 🧪 Data Validation

Run the following code after preprocessing to verify the dataset:

```python
print(df.shape)
print(df["DOCUMENT_NO"].nunique())
print(df["INJURY_STATUS"].value_counts().to_dict())
```

**Expected Output:**

```text
(9000, 29)
9000
{'Injury Reported': 8003, 'No Injury': 997}
```

## 📁 Output

After successful execution, the notebook generates:

📄 `Mining_Safety_Cleaned.csv`

This file contains the cleaned and processed mining accident dataset and can be downloaded from the Google Colab Files panel.

## ⚠️ Limitations

- The dataset may contain only partial records for 2026.
- Accident counts alone do not represent accident rates.
- Comparing accident rates across groups requires exposure data, such as total hours worked.
- Missing measurements are preserved during preprocessing.

## 🆘 Troubleshooting

- **Dataset not loading?** Check your internet connection and raw CSV link.
- **Variable not defined?** Run the notebook again from the first cell.
- **Library missing?** Install the required dependencies.

## 👩‍💻 Author

\<p align="center">
&#x20; \<b>Sharnitha Raj\</b>
&#x20; \<br/>
&#x20; Data Analytics | Python
&#x20; \<br/>\<br/>
&#x20; \<a href="[https://github.com/Sharnitharaj](https://github.com/Sharnitharaj)">
&#x20;   \<img src="[https://img.shields.io/badge/GitHub-Sharnitharaj-black?logo=github](https://img.shields.io/badge/GitHub-Sharnitharaj-black?logo=github)" />
&#x20; \</a>
\</p>

## 📜 Version History

### 🆕 Current Revision

- Standardized category labels.
- Corrected injury status classification.
- Added statistical summaries.
- Regenerated all 16 visualizations.

### 🔹 Initial Analysis

- Loaded and inspected the raw accident reports.
- Explored accident trends and injury outcomes.

## 📄 License

No license has been specified for this project.

## 🙏 Acknowledgments

- [U.S. Mine Safety and Health Administration (MSHA)](https://arlweb.msha.gov/opengovernmentdata/DataSets/Accidents.zip) – For providing the original mining accident data.
- [Python Basic Project](https://github.com/geethag-sys/Python_basic_project/blob/main/README.md) – For the README format reference.

---

\<p align="center">
&#x20; ⭐ \<b>Thank you for visiting this project!\</b> ⭐
&#x20; \<br/>
&#x20; \<i>Turning mining accident data into meaningful safety insights.\</i>
\</p>
