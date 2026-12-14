<div align="center">

# Startup Expansion Analytics

**A Python and Power BI case study exploring store expansion, revenue, marketing investment, and regional performance.**

![Python](https://img.shields.io/badge/Python-EDA%20%26%20Preparation-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Interactive%20Report-F2C811?style=for-the-badge&logo=powerbi&logoColor=111111)
![CSV](https://img.shields.io/badge/Data-CSV-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)
![License](https://img.shields.io/github/license/Sohila-Khaled-Abbas/Startup-Expansion-Analysis-Dashboard?style=for-the-badge)

[Power BI report file](src/PowerBI-Report.pbix) · [Python notebook](src/data_preprocessing_and_analysis.ipynb) · [Portfolio](https://sohila-khaled-abbas.vercel.app/work/)

</div>

---

## Project overview

This project examines a startup's store-expansion dataset across US regions. Python is used for initial data preparation and exploratory analysis, while Power BI presents the resulting commercial and geographic views in an interactive report.

The analysis is organized around business questions rather than a single headline score: how revenue varies by region and store maturity, how marketing investment is distributed, and how store-level performance compares.

## Dashboard pages

| Page | Focus |
| --- | --- |
| Overview | High-level business and store performance indicators |
| Marketing and revenue | Marketing investment and revenue patterns |
| Geographic analysis | Regional and state-level performance |
| Performance analysis | New-versus-existing store comparisons and ROI measures |
| Detailed table | Store-level records for further exploration |

## Analytical workflow

1. Review the source CSV in the data directory.
2. Use the Python notebook to inspect, clean, and prepare the data.
3. Open the Power BI report to explore the model and report pages.
4. Compare results by region, store, marketing investment, and other available attributes.

## Repository contents

| Path | Description |
| --- | --- |
| data/startups-expansion-modified.csv | Dataset used by the project |
| src/data_preprocessing_and_analysis.ipynb | Python preparation and EDA notebook |
| src/PowerBI-Report.pbix | Power BI report |
| images/ | Dashboard page screenshots |
| docs/Startup-Expansion-Analysis-Dashboard.pdf | Supporting project report |
| LICENSE | License information |

## Open the project

### Python notebook

Clone the repository, install the packages used by the notebook, then open the notebook in Jupyter.

    git clone https://github.com/Sohila-Khaled-Abbas/Startup-Expansion-Analysis-Dashboard.git
    cd Startup-Expansion-Analysis-Dashboard
    python -m pip install pandas numpy matplotlib seaborn jupyter
    jupyter notebook src/data_preprocessing_and_analysis.ipynb

Install any additional packages required by the notebook if prompted.

### Power BI report

Open src/PowerBI-Report.pbix in Power BI Desktop. If the report requests a source path, select data/startups-expansion-modified.csv, then refresh the model.

## Screenshots

The images directory contains report captures for the overview, marketing and revenue, geographic, performance, and detailed-table pages.

## Interpretation notes

Revenue and ROI values in the report are calculated from the dataset and model assumptions. Check the underlying measure definitions and units before comparing percentages or using a metric as a business recommendation. The figures are descriptive results for this case-study dataset, not independently verified startup financial results.

## License

See the LICENSE file for the applicable terms.
