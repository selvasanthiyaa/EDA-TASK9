EDA-TASK_9
README – Exploratory Data Analysis (EDA) Task 9
1. Project Title
Exploratory Data Analysis on House Sales Dataset

2. Overview
Exploratory Data Analysis (EDA) is the process of examining and understanding a dataset by checking its structure, identifying missing values, detecting duplicate records, analyzing statistical information, and performing data cleaning.

In this project, EDA is performed on the House Sales dataset using Python. The dataset contains information about house prices, bedrooms, bathrooms, living area, lot size, construction year, renovation year, and other property-related details.

3. Objective
To understand the structure of the house sales dataset.
To identify missing values and duplicate records.
To clean invalid zero values in bedrooms and bathrooms.
To handle missing numerical values.
To convert the date column into datetime format.
To create new features such as house age and renovation age.
To calculate price per square foot.
To prepare the dataset for further analysis.
4. Tools and Technologies
Python
Google Colab / Jupyter Notebook
Pandas
NumPy
Matplotlib
Seaborn
5. Dataset Description
Dataset Name: kc_house_data.csv

The dataset contains 21,613 rows and 21 columns.

Column	Description
id	House identification number
date	Date of house sale
price	Sale price of the house
bedrooms	Number of bedrooms
bathrooms	Number of bathrooms
sqft_living	Living area in square feet
sqft_lot	Lot size in square feet
floors	Number of floors
waterfront	Waterfront property indicator
view	Property view rating
condition	Condition of the house
grade	Construction and design grade
sqft_above	Area above basement
sqft_basement	Basement area
yr_built	Year the house was built
yr_renovated	Year the house was renovated
zipcode	Postal code
lat	Latitude
long	Longitude
sqft_living15	Average living area of nearby houses
sqft_lot15	Average lot size of nearby houses
6. Importing Libraries
Code
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
Output
The required Python libraries were imported successfully.

7. Loading the Dataset
Code
df = pd.read_csv("/content/kc_house_data.csv")
Output
The dataset was loaded successfully into a Pandas DataFrame.

8. Displaying the First Five Records
Code
print(df.head())
Output
           id             date     price  bedrooms  bathrooms
0  7129300520  20141013T000000  221900.0         3       1.00
1  6414100192  20141209T000000  538000.0         3       2.25
2  5631500400  20150225T000000  180000.0         2       1.00
3  2487200875  20141209T000000  604000.0         4       3.00
4  1954400510  20150218T000000  510000.0         3       2.00
The first five records were displayed to understand the dataset.

9. Displaying the Last Five Records
Code
print(df.tail())
Output
       id             date     price  bedrooms  bathrooms
21608  263000018  20140521T000000  360000.0         3       2.50
21609  6600060120  20150223T000000  400000.0         4       2.50
21610  1523300141  20140623T000000  402101.0         2       0.75
21611  291310100   20150116T000000  400000.0         3       2.50
21612  1523300157  20141015T000000  325000.0         2       0.75
The last five records were displayed successfully.

10. Checking Dataset Information
Code
print(df.info())
Output
RangeIndex: 21613 entries, 0 to 21612
Data columns (total 21 columns)

All columns contain 21613 non-null values.

Data types:
float64 - 5 columns
int64   - 15 columns
object  - 1 column

Memory Usage: approximately 3.5 MB
The dataset contains 21 columns with different numerical and categorical data types.

11. Checking Dataset Shape
Code
print("Shape:", df.shape)
Output
Shape: (21613, 21)
The dataset contains 21,613 rows and 21 columns.

12. Displaying Column Names
Code
print(df.columns)
Output
Index(['id', 'date', 'price', 'bedrooms', 'bathrooms',
       'sqft_living', 'sqft_lot', 'floors', 'waterfront',
       'view', 'condition', 'grade', 'sqft_above',
       'sqft_basement', 'yr_built', 'yr_renovated',
       'zipcode', 'lat', 'long', 'sqft_living15',
       'sqft_lot15'],
      dtype='object')
All column names were displayed successfully.

13. Descriptive Statistical Analysis
Code
print(df.describe())
Output – Important Statistics
Statistic	Price	Bedrooms	Bathrooms	Living Area
Count	21613	21613	21613	21613
Mean	540,088.14	3.37	2.11	2079.90
Standard Deviation	367,127.20	0.93	0.77	918.44
Minimum	75,000	0	0	290
Median	450,000	3	2.25	1910
Maximum	7,700,000	33	8	13,540
The descriptive statistics provide information about the distribution of numerical values in the dataset.

14. Checking Missing Values
Code
print(df.isnull().sum())

print(
    "Total missing values:",
    df.isnull().sum().sum()
)
Output
id               0
date             0
price            0
bedrooms         0
bathrooms        0
sqft_living      0
sqft_lot         0
floors           0
waterfront        0
view              0
condition         0
grade             0
sqft_above        0
sqft_basement     0
yr_built          0
yr_renovated      0
zipcode           0
lat               0
long              0
sqft_living15     0
sqft_lot15        0

Total missing values: 0
No missing values were found in the original dataset.

15. Checking and Removing Duplicate Records
Code
print("Duplicate values:", df.duplicated().sum())

df = df.drop_duplicates()
Output
Duplicate values: 0
No duplicate records were found. The drop_duplicates() function was used to remove duplicate rows if present.

16. Cleaning Invalid Zero Values
Code
df['bedrooms'] = df['bedrooms'].replace(0, np.nan)

df['bathrooms'] = df['bathrooms'].replace(0, np.nan)

df['bedrooms'] = df['bedrooms'].fillna(
    df['bedrooms'].median()
)

df['bathrooms'] = df['bathrooms'].fillna(
    df['bathrooms'].median()
)

print("Invalid zero values cleaned")

print(
    df[['bedrooms', 'bathrooms']].isnull().sum()
)
Output
Invalid zero values cleaned

bedrooms     0
bathrooms    0
Zero values in the bedrooms and bathrooms columns were replaced with missing values and filled using the median of their respective columns.

17. Handling Missing Numerical Values
Code
print(df.isnull().sum())

for col in df.select_dtypes(
    include=np.number
).columns:

    df[col] = df[col].fillna(
        df[col].median()
    )

print("Missing values handled successfully")
Output
Missing values handled successfully
Missing values in numerical columns were handled using the median value.

Note: The renovation_age column contains missing values for houses that were not renovated. These missing values are expected because the notebook uses NaN when yr_renovated is 0.

18. Converting Date Column
Code
df['date'] = pd.to_datetime(
    df['date'],
    format='%Y%m%dT%H%M%S',
    errors='coerce'
)

df['sale_year'] = df['date'].dt.year

df['sale_month'] = df['date'].dt.month

print(
    df[['date', 'sale_year', 'sale_month']].head()
)
Output
        date  sale_year  sale_month
0 2014-10-13       2014          10
1 2014-12-09       2014          12
2 2015-02-25       2015           2
3 2014-12-09       2014          12
4 2015-02-18       2015           2
The date column was converted into datetime format. Sale year and sale month were extracted from the date.

19. Calculating House Age
Code
df['house_age'] = (
    df['sale_year'] - df['yr_built']
)

print(
    df[['yr_built', 'sale_year', 'house_age']].head()
)
Output
   yr_built  sale_year  house_age
0       1955       2014         59
1       1951       2014         63
2       1933       2015         82
3       1965       2014         49
4       1987       2015         28
House age was calculated by subtracting the construction year from the sale year.

20. Calculating Renovation Age
Code
df['renovation_age'] = np.where(
    df['yr_renovated'] > 0,
    df['sale_year'] - df['yr_renovated'],
    np.nan
)

print(
    df[['yr_renovated', 'renovation_age']].head()
)
Output
   yr_renovated  renovation_age
0              0             NaN
1           1991            23.0
2              0             NaN
3              0             NaN
4              0             NaN
Renovation age was calculated for renovated houses. Houses that were not renovated have a missing renovation age.

21. Calculating Price per Square Foot
Code
df['price_per_sqft_living'] = (
    df['price'] / df['sqft_living']
)

df['price_per_sqft_lot'] = (
    df['price'] / df['sqft_lot']
)

print(
    df[['price',
        'price_per_sqft_living',
        'price_per_sqft_lot']].head()
)
Output
      price  price_per_sqft_living  price_per_sqft_lot
0  221900.0             188.050847           39.274336
1  538000.0             209.338521           74.288870
2  180000.0             233.766234           18.000000
3  604000.0             308.163265          120.800000
4  510000.0             303.571429           63.118812
Two new columns were created to calculate the price per square foot of living area and lot area.

22. Conclusion
Exploratory Data Analysis was performed on the House Sales dataset using Python. The dataset contains 21,613 records and 21 columns.

The dataset was inspected using head, tail, info, shape, columns, and describe functions. Missing values and duplicate records were checked. Invalid zero values in bedrooms and bathrooms were cleaned using median values.

The date column was converted into datetime format, and new features such as sale year, sale month, house age, renovation age, price per square foot of living area, and price per square foot of lot area were created.

The dataset was prepared for further analysis and property sales insights.

Note: The notebook's shown code includes data inspection, cleaning, and feature engineering. It does not show graph-generation code or a final CSV export, so those operations are not listed as completed tasks.
