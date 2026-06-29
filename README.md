# Elevate Labs - Task 1: Data Cleaning and Preprocessing

## Objective

The objective of this task was to clean and preprocess a raw dataset by handling missing values, removing duplicates, standardizing data formats, and preparing the dataset for analysis.

## Dataset

* **Dataset Used:** Netflix Movies and TV Shows Dataset
* **Source:** Kaggle

## Tools Used

* Python
* Pandas
* Jupyter Notebook

## Data Cleaning Steps Performed

1. Loaded the dataset using Pandas.
2. Identified missing values using `isnull().sum()`.
3. Filled missing values in `director`, `cast`, and `country` columns.
4. Handled missing values in `rating` and `duration` columns using mode values.
5. Removed rows with missing `date_added` values.
6. Checked and removed duplicate records.
7. Converted the `date_added` column to datetime format.
8. Verified and corrected data types where necessary.
9. Saved the cleaned dataset for further analysis.

## Files Included

* `netflix_titles.csv` - Original dataset
* `cleaned_netflix_dataset.csv` - Cleaned dataset
* `Data_Cleaning.ipynb` - Jupyter Notebook containing the cleaning process
* Screenshots of important steps

## Outcome

The dataset was successfully cleaned and prepared for analysis and visualization. This task provided hands-on experience with real-world data preprocessing techniques.

## Internship

This project was completed as part of the **Data Analyst Internship at Elevate Labs**.
