# ⛏️ Mining Safety & Accident Risk Analytics

<p align="center">
  <img src="https://img.shields.io/badge/Python-3-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-purple?logo=pandas" />
  <img src="https://img.shields.io/badge/Matplotlib-Visualization-orange" />
  <img src="https://img.shields.io/badge/Seaborn-Statistical%20Plots-teal" />
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

## 📌 Project Overview

**Mining Safety & Accident Risk Analytics** is a Python and Power BI data analysis project that explores **9,000 U.S. mining accident reports** recorded between 2000 and 2026.

The project focuses on identifying accident patterns, understanding injury severity, comparing outcomes across mine types and employee occupations, and analyzing lost workdays.

[📊 View both dashboards](./Mining_Safety_Dashboards.pdf) · [☁️ Open the Colab analysis](https://colab.research.google.com/drive/1R-y-ZNaBFGOuzbdZYz8_Py6It4awSuNq#scrollTo=MiningDashboard)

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
| 📊 Power BI Desktop | Data modeling, DAX measures and interactive reporting |

## 📂 Dataset Information

- **Dataset:** U.S. Mining Accident Reports
- **Total Records:** 9,000
- **Original Columns:** 25
- **Final Columns:** 29
- **Time Period:** 2000–2026
- **Unique Document Numbers:** 9,000

📥 [Raw mining dataset](./Mining%20Analysis%20Dataset/Mining_Safety_Raw_Dataset.csv)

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
| Most frequent accident types | **Two categories tied at 1,010 reports each** |
| Total recorded workdays lost | **214,890** |
| Fatality reports | **55** |
| Reports for Struck by... NEC             |                    **1,010** |
| Reports for Over-exertion NEC            |                    **1,010** |

### ⏳ Lost Workdays Analysis

Among the 7,450 reports with known lost workday measurements:

- **Median Lost Workdays:** 0 days
- **Average Lost Workdays:** 28.84 days

- **Long absences** — 743 reports (9.97% of those with known values) accounted for 147,084 lost days (68.45%). Each involved more than 90 days away.
- **Injury impact** — Back injuries accounted for 43,545 lost days, 3.43 times the total for finger and thumb injuries, despite fewer reports.
- **Mine type** — Falling objects accounted for 10.80% of coal reports and 6.15% of metal/nonmetal reports.
- **Manual lifting** — Back injuries appeared in 286 of 530 lifting-related overexertion reports and accounted for 12,150 lost days.

💡 Review lifting aids and falling-object controls. Consider accident insurance to help severely injured workers cover medical expenses, rehabilitation and lost income.

**Note:** NEC means "Not Elsewhere Classified."

## 📉 Data Visualizations

The notebook contains **18 visualizations** covering different aspects of mining accidents, including:

- 📈 Accident trends over the years.
- 🩹 Injury severity distribution.
- ⛏️ Accidents by mine type.
- 👷 Accidents by occupation.
- ⚠️ Most common accident types.
- ⏳ Lost workdays distribution.
- 📊 Employee experience analysis.
- 🔍 Other accident and injury patterns.

### 📊 Dashboards

| Page | Dashboard | What it shows |
| :--- | :--- | :--- |
| 1 | Power BI | Five KPI cards, eight charts and two slicers for year and mine type |
| 2 | Google Colab | Four KPI cards and 18 panels covering trends, mine types, injuries, work impact, experience and risk |

The Power BI model links **Dim Date**, **Dim Mine Type** and **Dim Injury** to **Fact Mining** through one-to-many relationships. The [two-page PDF](./Mining_Safety_Dashboards.pdf) shows the unfiltered view. Slicers are interactive in Power BI Desktop.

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
5. Run the analysis cells in order. Skip the Colab-only download cell when running locally.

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

- 📄 `Mining_Safety_Cleaned.csv` — cleaned records
- 📊 `Mining_Safety_Dashboard.png` — Python dashboard

Both files are available in the Colab Files panel after execution.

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

<p align="center">
  <b>Sharnitha Raj</b>
  <br/>
  Data Analytics | Python | Power BI
  <br/><br/>
  <a href="https://github.com/Sharnitharaj">
    <img src="https://img.shields.io/badge/GitHub-Sharnitharaj-black?logo=github" />
  </a>
</p>

## 📜 Version History

### 🆕 Current Revision

- Standardized category labels.
- Corrected injury status classification.
- Added statistical summaries.
- Added weekday and body-part analysis, bringing the total to 18 charts.
- Added Google Colab and Power BI dashboards.

### 🔹 Initial Analysis

- Loaded and inspected the raw accident reports.
- Explored accident trends and injury outcomes.

## 📄 License

No license has been specified for this project.

## 🙏 Acknowledgments

- [U.S. Mine Safety and Health Administration (MSHA)](https://arlweb.msha.gov/opengovernmentdata/DataSets/Accidents.zip) – For providing the original mining accident data.
- [Python Basic Project](https://github.com/geethag-sys/Python_basic_project/blob/main/README.md) – For the README format reference.

---
<p align="center">
  ⭐ <b>Thank you for visiting this project!</b> ⭐
  <br/>
  <i>Turning mining accident data into meaningful safety insights.</i>
</p>

