# Google Play Store Data Analysis

## Project Overview
This project performs Exploratory Data Analysis (EDA) on the Google Play Store dataset to understand app distribution, ratings, popularity, reviews, and pricing patterns.

## Objectives
- Analyze app distribution across categories.
- Study average ratings across categories.
- Compare free and paid applications.
- Understand the distribution of app ratings.
- Explore the relationship between installs and user reviews.

## Dataset
- **Source:** [Google Play Store Apps – Kaggle](https://www.kaggle.com/datasets/lava18/google-play-store-apps)
- **Original records:** 10,841
- **Records after cleaning:** 10,357
- **Features:** 13 columns

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Data Cleaning
- Removed one malformed record.
- Removed 483 duplicate records.
- Handled missing application type using available price information.
- Converted Reviews, Installs and Price into numeric formats.
- Converted app sizes into MB.
- Converted Last Updated into datetime format.
- Preserved missing ratings rather than filling them with assumed values.

## Key Findings
- Free applications account for approximately 92.61% of the cleaned dataset.
- Paid applications account for approximately 7.39%.
- FAMILY is the category with the highest number of app records.
- EVENTS has the highest average category rating among the top 10 categories analyzed, at approximately 4.44.
- App ratings are concentrated largely in the higher rating range.
- The installs-versus-reviews analysis explores the relationship between app popularity and user engagement.

## Visualizations
1. Apps by Category
2. Average Rating by Category
3. Free vs Paid Apps
4. App Rating Distribution
5. Installs vs Reviews

## Project Structure
```text
Data-Analytics-Level-2-Google-Play-Store/
├── dataset/
│   └── googleplaystore.csv
├── notebook/
│   └── Google_Play_Store_Analysis.ipynb
├── screenshots/
│   ├── apps_by_category.png
│   ├── average_rating_by_category.png
│   ├── free_vs_paid_apps.png
│   ├── app_rating_distribution.png
│   └── installs_vs_reviews.png
└── README.md
```

## Conclusion
The analysis highlights the dominance of free applications, differences in app distribution across categories, and generally high ratings among rated applications. The visualizations provide insights into app popularity and user engagement.

## Internship
Completed as part of the Oasis Infobyte Data Analytics Internship (OIB-SIP).