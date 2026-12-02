# 🏡 King County House Sales --- Exploratory Data Analysis



------------------------------------------------------------------------

## 📌 Project Overview

This project explores the **King County House Sales** dataset through an
Exploratory Data Analysis (EDA) workflow. The notebook focuses on
understanding the dataset, checking data quality, preparing date-related
fields, and creating useful property-level features for further
analysis.

The goal is to turn raw house-sale records into a more analysis-ready
dataset and build a foundation for understanding the factors associated
with property prices.

## 📂 Project Files

  ----------------------------------------------------------------------------
  File                                     Description
  ---------------------------------------- -----------------------------------
  `EDA_task_9.ipynb`                       Jupyter Notebook containing the EDA
                                           and feature-engineering workflow

  `kc_house_data - kc_house_data(3).csv`   Source dataset containing
                                           house-sale records
  ----------------------------------------------------------------------------

## 📊 Dataset at a Glance

  Metric                             Value
  ------------------------------ ---------
  Total records                     21,613
  Total columns                         21
  Missing values in source CSV           0
  Duplicate rows in source CSV           0
  Target / analysis variable       `price`

The dataset contains property characteristics, sale information,
location coordinates, and nearby-property measurements.

### Main columns

  -----------------------------------------------------------------------
  Category                            Columns
  ----------------------------------- -----------------------------------
  Sale details                        `id`, `date`, `price`

  Property size                       `sqft_living`, `sqft_lot`,
                                      `sqft_above`, `sqft_basement`

  Rooms & structure                   `bedrooms`, `bathrooms`, `floors`

  Property quality                    `waterfront`, `view`, `condition`,
                                      `grade`

  Property age                        `yr_built`, `yr_renovated`

  Location                            `zipcode`, `lat`, `long`

  Nearby property measurements        `sqft_living15`, `sqft_lot15`
  -----------------------------------------------------------------------

## 🧰 Tools & Libraries

-   **Python** --- analysis and data processing
-   **Pandas** --- loading, inspecting, and transforming tabular data
-   **NumPy** --- numerical operations and handling invalid values
-   **Matplotlib** --- plotting foundation
-   **Seaborn** --- statistical visualization

## 🔎 Workflow

### 1. Import libraries and load the data

The notebook imports the required Python libraries and reads the CSV
file into a Pandas DataFrame.

### 2. Initial data inspection

The notebook uses common Pandas methods to understand the structure and
quality of the dataset:

-   `head()` --- preview the first rows
-   `shape` --- check the number of rows and columns
-   `describe()` --- inspect descriptive statistics
-   `info()` --- review column data types and non-null counts
-   `isnull().sum()` --- check missing values

### 3. Date conversion

The original `date` field is converted into Pandas datetime format using
the date portion of the source values.

### 4. Date-based feature engineering

The following features are extracted from the sale date:

  New feature      Meaning
  ---------------- -------------------------------------------
  `Sale_Year`      Year in which the property was sold
  `Sale_Month`     Month in which the property was sold
  `Sale_Quarter`   Calendar quarter of the sale (`Q1`--`Q4`)

### 5. Property age feature

`House_Age` is calculated by subtracting the construction year from the
sale year:

`House_Age = Sale_Year - yr_built`

Negative age values are replaced with `NaN` because they indicate a
construction year later than the recorded sale year.

### 6. Renovation age feature

`Renovation_Age` represents the number of years between renovation and
sale.

-   It is calculated only when `yr_renovated` is greater than zero.
-   Properties with no recorded renovation are assigned `NaN` for this
    feature.
-   Negative renovation ages are also replaced with `NaN`.

### 7. Price-per-area features

Two additional numerical features are created:

  New feature               Calculation
  ------------------------- -----------------------
  `Price_Per_Sqft_Living`   `price / sqft_living`
  `Price_Per_Sqft_Lot`      `price / sqft_lot`

Zero denominators are replaced with `NaN` during division to avoid
invalid results.

## ✨ Engineered Features Summary

  Feature                   Purpose
  ------------------------- -----------------------------------------------
  `Sale_Year`               Compare sales across years
  `Sale_Month`              Study monthly sales patterns
  `Sale_Quarter`            Group sales by quarter
  `House_Age`               Understand the age of a property at sale
  `Renovation_Age`          Measure time since renovation, where recorded
  `Price_Per_Sqft_Living`   Compare price relative to living area
  `Price_Per_Sqft_Lot`      Compare price relative to lot area

## ▶️ How to Run

1.  Download or clone this project folder.

2.  Keep the notebook and CSV dataset in the same folder.

3.  Install the required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn jupyter
    ```

4.  Open Jupyter Notebook:

    ``` bash
    jupyter notebook
    ```

5.  Open `EDA_task_9.ipynb` and run the cells from top to bottom.

    If needed, update the CSV loading line to match the location of your
    file:

    ``` python
    df = pd.read_csv("kc_house_data - kc_house_data(3).csv")
    ```

## 📈 Possible Next Steps

-   Explore the distribution of house prices and living area.
-   Compare prices by bedrooms, bathrooms, grade, and condition.
-   Investigate relationships between living area and sale price.
-   Examine sale trends by year, month, and quarter.
-   Review outliers and unusual values before modeling.
-   Create clear visualizations using Matplotlib and Seaborn.

## 📝 Notes

-   The dataset inspection figures above describe the original CSV file.
-   The notebook currently demonstrates data inspection and feature
    engineering; additional visual analysis can be added as the project
    develops.
-   `NaN` in `House_Age` or `Renovation_Age` is intentional when a
    calculated age is invalid or renovation information is unavailable.
    It should not automatically be treated as an ordinary missing source
    value.

------------------------------------------------------------------------

