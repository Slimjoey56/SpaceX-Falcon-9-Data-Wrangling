# SpaceX Falcon 9 Data Wrangling and Outcome Labelling

> **This repository has moved.** It is now stage `03-data-wrangling` of the combined project, with its full commit history:
> **[spacex-falcon9-landing-prediction/03-data-wrangling](https://github.com/Slimjoey56/spacex-falcon9-landing-prediction/tree/main/03-data-wrangling)**
>
> This copy is archived and will not be updated.


**Exploring the launch dataset and converting landing outcomes into the binary training label used by the machine learning models.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## What this notebook does

- Profiles the dataset: missing values, data types and launch counts per site (**CCAFS SLC-40: 55**, **KSC LC-39A: 22**, **VAFB SLC-4E: 13**).
- Counts launches per orbit type. **GTO (27)** and **ISS (21)** are the most common.
- Breaks down the eight landing outcome types, for example `True ASDS` (drone ship landing, 41), `None None` (no landing attempt, 19) and `True RTLS` (return to launch site, 14).
- Groups the failed or not-attempted outcomes into a set of *bad outcomes* and creates a binary **`Class`** label (1 = landed, 0 = did not land).

## Key result

The overall landing success rate across the 90 launches is **66.7%**. That figure is the baseline the machine learning models need to beat.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook "SpaceX Falcon 9 Data Wrangling.ipynb"
```

## Part of the SpaceX Falcon 9 landing prediction project

This repository is one stage of an end-to-end data science project (the IBM Data Science Professional Certificate capstone) that predicts whether a Falcon 9 first stage will land successfully. A successful landing allows the booster to be reused, which is the main reason SpaceX launches cost far less than other providers'.

| # | Stage | Repository |
|:-:|---|---|
| 1 | Data collection from the SpaceX REST API | [SpaceX-Launch-Data-Collection-and-Wrangling](https://github.com/Slimjoey56/SpaceX-Launch-Data-Collection-and-Wrangling) |
| 2 | Data collection by web scraping Wikipedia | [SpaceX-Launch-Data-Web-Scraping](https://github.com/Slimjoey56/SpaceX-Launch-Data-Web-Scraping) |
| **3** | **Data wrangling and outcome labelling** | **[SpaceX-Falcon-9-Data-Wrangling](https://github.com/Slimjoey56/SpaceX-Falcon-9-Data-Wrangling)** ← you are here |
| 4 | Exploratory analysis with SQL | [spacex-launch-data-sql-analysis](https://github.com/Slimjoey56/spacex-launch-data-sql-analysis) |
| 5 | Exploratory analysis with visualisation | [spacex_launch_data_eda](https://github.com/Slimjoey56/spacex_launch_data_eda) |
| 6 | Launch site mapping with Folium | [SpaceX-Launch-Site-Location-Analysis](https://github.com/Slimjoey56/SpaceX-Launch-Site-Location-Analysis) |
| 7 | Machine learning prediction | [SpaceX-Machine-Learning-Prediction-Part-5-v1](https://github.com/Slimjoey56/SpaceX-Machine-Learning-Prediction-Part-5-v1) |

## Author

**Jehosaphat Brobbey Impiani**
[GitHub](https://github.com/Slimjoey56) · [LinkedIn](https://www.linkedin.com/in/jehosaphat-brobbey-impiani-9797b8252/)
