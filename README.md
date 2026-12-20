# EDA and Feature Engineering: Google Play Store Apps

**Name:** <Khushi N Harikantra> | **USN:** <4SF25CI065> | **Section:** <3B>

## 1. Project overview
This project cleans and explores the Google Play Store apps dataset and creates new features from it. It covers loading the data, finding and fixing data quality problems, exploratory data analysis with plots, feature engineering and final documentation.

## 2. Dataset
* **File:** `googleplaystore.csv` (original, not modified)
* **Source:** https://raw.githubusercontent.com/krishnaik06/playstore-Dataset/main/googleplaystore.csv
* **Domain:** mobile app market, one row for each app
* **Columns (13):** App, Category, Rating, Reviews, Size, Installs, Type, Price, Content Rating, Genres, Last Updated, Current Ver, Android Ver

## 3. Objectives
1. Load and inspect a real-world dataset with Python and Pandas.
2. Find and fix missing values, duplicates, wrong data types, inconsistent categories and invalid records.
3. Perform univariate, bivariate and multivariate analysis with visualisations.
4. Create at least 10 meaningful engineered features (no data leakage).
5. Document the methodology, findings, assumptions and limitations.

## 4. Notebook structure (`EDA_Feature_Engineering.ipynb`, one notebook with 5 parts)
| Part | Task | What it does |
|---|---|---|
| Part 1: Dataset Understanding | Task 1 | Source, meaning of columns, shape, data types, memory usage, samples |
| Part 2: Data Cleaning | Task 2 | Missing values, duplicates, data types, categories, invalid row, outliers; saves `googleplaystore_cleaned.csv` |
| Part 3: EDA | Task 3 | Statistics, univariate / bivariate / multivariate plots, 15 insights |
| Part 4: Feature Engineering | Task 4 | 16 new features with validation; saves `googleplaystore_processed.csv` |
| Part 5: Final Analysis | Task 5 | Dimensions, summary, assumptions, limitations, conclusion |

## 5. Methodology
* **Cleaning:** dropped the one invalid row (rating 19, shifted columns); dropped duplicate rows and repeated app names (kept the row with the most reviews); converted Reviews, Size, Installs, Price and Last Updated to numbers and dates; made category names readable; filled the missing Type with Free (price 0); filled missing Current_Ver and Android_Ver with Unknown; kept missing Rating empty; kept outliers because they are real values.
* **EDA:** describe(), histograms, count plots, bar charts, box plots, scatter plots, correlation heatmap, pivot heatmap and pair plot.
* **Feature engineering:** date features, mathematical features, binning, text-to-number features, encoding and aggregation features.

## 6. Key findings
> After running Part 3, paste the 15 printed "Insight" lines here.

## 7. Engineered features (16)
| Feature | Meaning |
|---|---|
| Update_Year, Update_Month, Update_Weekday | Parts of the last update date |
| Days_Since_Update | Age of the last update |
| Is_Paid | 1 if the app is paid |
| Log_Installs, Log_Reviews | Log values to reduce skew |
| Reviews_per_Install | Reviews divided by installs |
| Installs_Level, Size_Group, Price_Group | Groups made from numbers |
| Min_Android_Version | Minimum Android version as a number |
| Num_Genres | Number of genres |
| Content_Rating_Code | Content rating as an order 0 to 4 |
| Category_App_Count, Category_Avg_Installs | Facts about the app's category |

`Rating` is not used to build any feature, so there is no data leakage when predicting `Rating`.

## 8. Dataset dimensions
> Fill in from Part 5: original rows x columns, cleaned rows x columns, final rows x columns.

## 9. Files in this repository
* `EDA_Feature_Engineering.ipynb` : the complete notebook (Parts 1 to 5)
* `googleplaystore.csv` : original dataset
* `googleplaystore_cleaned.csv` : after cleaning
* `googleplaystore_processed.csv` : cleaned data plus engineered features
* `README.md`

## 10. How to run
```
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook
```
Keep all files in the same folder, open `EDA_Feature_Engineering.ipynb` and choose *Run All*.

## 11. Assumptions and limitations
* Installs is a range (for example 1,000+), used as an approximate count.
* The latest update date in the data is treated as the date the data was collected.
* The data is one snapshot, so there is no change over time.
* Many apps have no rating, so rating results describe rated apps only.
* Correlation does not mean cause and effect.
