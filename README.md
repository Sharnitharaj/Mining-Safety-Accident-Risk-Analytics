# Project Title

Mining Safety & Accident Risk Analytics

## Description

This project uses Python to analyze 9,000 U.S. mining accident reports from 2000 through 2026. It examines which accident types appear most often, how injury outcomes differ across mine types and occupations, and how much work time was lost.

The analysis standardizes category labels, checks for duplicates, and preserves missing measurements. Four derived fields expand the original 25 columns to 29. The notebook includes descriptive statistics and 16 visualizations.

### Key Findings

* 8,003 reports recorded at least one injury. Together, they accounted for 8,483 injuries.
* The remaining 997 reports recorded zero injuries.
* Days Away From Work Only was the most common severity category, with 2,898 reports.
* Struck by... NEC and Over-exertion NEC tied for the most frequent accident type, with 1,010 reports each. NEC means “not elsewhere classified.”
* Among 7,450 reports with known lost workdays, the median was 0 days and the mean was 28.84 days. A small number of long absences raised the average.

The dataset may cover only part of 2026. Comparing accident rates across groups requires exposure data such as hours worked.

## Getting Started

### Dependencies

* Python 3
* Google Colab or Jupyter Notebook
* Pandas, NumPy, Matplotlib, and Seaborn
* Internet access to load the [raw CSV](./Mining%20Safety%20Analysis%20-%20Raw%20Dataset.csv) from GitHub

### Installing

* Open the [project notebook in Google Colab](https://colab.research.google.com/drive/1R-y-ZNaBFGOuzbdZYz8_Py6It4awSuNq?usp=sharing).
* Select **File → Save a copy in Drive** to keep your own editable version.
* For local use, download the notebook as an `.ipynb` file and run these commands in a terminal.

```bash
python -m pip install jupyter "pandas>=2.0" numpy matplotlib "seaborn>=0.13"
jupyter notebook
```

### Executing program

* In Colab, select **Runtime → Run all**. In Jupyter, open the downloaded notebook and run all cells in order.
* Review the data quality checks and statistical summaries.
* Explore the charts for accident trends, injury severity, employee experience, and workdays lost.
* The final cell exports `Mining_Safety_Cleaned.csv`. In Colab, download it from the **Files** panel.

## Help

If the dataset fails to load, check the raw CSV link above. If a variable is undefined, rerun the notebook from the first cell.

After preprocessing, run this check in a notebook cell.

```python
print(df.shape)
print(df["DOCUMENT_NO"].nunique())
print(df["INJURY_STATUS"].value_counts().to_dict())
```

Expected output

```text
(9000, 29)
9000
{'Injury Reported': 8003, 'No Injury': 997}
```

## Authors

**Sharnitha Raj**  
GitHub [@Sharnitharaj](https://github.com/Sharnitharaj)

## Version History

* **Current revision**
    * Standardized category labels and corrected injury status classification.
    * Added statistical summaries and regenerated all 16 charts.
* **Initial analysis**
    * Loaded and inspected the raw accident reports.
    * Explored accident trends and injury outcomes.

## License

No license is specified in this README.

## Acknowledgments

* [U.S. Mine Safety and Health Administration (MSHA)](https://arlweb.msha.gov/opengovernmentdata/DataSets/Accidents.zip) for the original accident data.
* [Python Basic Project](https://github.com/geethag-sys/Python_basic_project/blob/main/README.md) for the README format.
