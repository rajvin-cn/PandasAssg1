

**Netflix Movies & TV Shows Dataset**

*   Kaggle:

https://www.kaggle.com/datasets/shivamb/netflix-shows

*   Main file: netflix\_titles.csv
*   Important columns (for questions):  
    show\_id, type, title, director, cast, country, date\_added, release\_year, rating, duration, listed\_in, description ([Kaggle](https://www.kaggle.com/datasets/shivamb/netflix-shows?utm_source=chatgpt.com "Netflix Movies and TV Shows"))

* * *

**Online Retail E-Commerce Dataset**

*   Kaggle:

https://www.kaggle.com/datasets/carrie1/ecommerce-data

*   Main file: data.csv (sometimes just Ecommerce\_Data.csv etc.)
*   Important columns:  
    InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country ([Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data?utm_source=chatgpt.com "E-Commerce Data"))

* * *

**Daily Climate Time Series (Delhi)**

*   Kaggle:

https://www.kaggle.com/datasets/sumanthvrao/daily-climate-time-series-data

*   Main file: often DailyDelhiClimateTrain.csv / similar
*   Typical columns:  
    date, meantemp, humidity, wind\_speed, meanpressure ([Kaggle](https://www.kaggle.com/datasets/sumanthvrao/daily-climate-time-series-data?utm_source=chatgpt.com "Daily Climate time series data"))

(If column names differ slightly, adjust in your code.)

* * *

**🧪 General Instructions**

*   Use **pandas** for all operations.
*   Wherever possible:
    *   Show **head**, **tail**, info(), describe().
    *   Use **boolean filtering**, **groupby**, **agg**, **value\_counts**, **pivot\_table**, **apply**, **lambda**, **datetime** parsing, etc.
*   Answer each question with **code + short comment** (for your students).

* * *

**Assignment Questions**

* * *

**A. Netflix Dataset**

Assume:

import pandas as pd

df\_netflix = pd.read\_csv("netflix\_titles.csv")

**Basic Exploration**

1.  Load the Netflix dataset and:
    *   Display the first 7 rows
    *   Show shape (rows, columns)
    *   Show column names
2.  Use info() and describe(include="all") to summarize the dataset.
    *   How many **non-null** values are there in each column?
3.  Check for duplicate rows.
    *   How many duplicates exist?
    *   Remove them and report the new shape.
4.  Find the count of:
    *   How many **Movies**
    *   How many **TV Shows**  
        using the type column.
5.  Show the **top 5 most frequent ratings** (column: rating) using value\_counts().

* * *

**Filtering & Selection**

6.  Select only **Movie titles released after 2015** (using release\_year).
    *   Display title, release\_year, rating.
7.  Filter all shows where country contains **"India"**.
    *   How many such titles are there?
8.  Display all titles directed by a **specific director** (choose one you see in the data), e.g. “Rajiv Chilaka”.
    *   Show title, type, release\_year.
9.  Find all TV Shows whose duration is **more than 3 Seasons**.
    *   Hint: duration will have values like "4 Seasons" → extract the number.
10.  From movies only, find all titles with duration **more than 120 minutes**.
11.  Filter all titles added to Netflix **in 2020** using date\_added.
    *   Convert date\_added to datetime and filter by year.
12.  Find shows where the listed\_in (genre) contains **"Documentaries"** and country is **not null**.

* * *

**Groupby, Aggregations & Insights**

13.  Group by **type** and show:
    *   How many titles in each type
    *   The earliest and latest release\_year in each type
14.  For each **country**, find how many titles are available.
    *   Show top 10 countries by number of titles.
15.  For each rating, count:
    *   how many **Movies**
    *   how many **TV Shows**  
        (Hint: group by rating and type and use unstack() or pivot\_table.)
16.  Extract **year from** **date\_added** (e.g., added\_year) and find:
    *   In which year did Netflix add the **maximum number of titles**?
17.  For movies only, compute **average release year** per rating.
    *   Sort ratings by this average release year.

* * *

**Text, Missing Values & Advanced**

18.  Handle missing values:
    *   Show count of missing values in each column.
    *   Fill missing country with "Unknown" and missing director with "No Director" (just for practice).
19.  Using str.contains, find all titles whose description mentions **"based on the true story"** (or just "true story").
    *   How many such titles are there?
20.  Create a new column content\_age\_group:
    *   If rating in \["G", "PG", "TV-Y", "TV-G"\] → "Kids/Family"
    *   If rating in \["PG-13", "TV-14"\] → "Teens"
    *   Else → "Adults"  
        Then count how many titles fall in each content\_age\_group.

* * *

**B. E-Commerce Online Retail Dataset**

Assume:

import pandas as pd

df\_ecom = pd.read\_csv("data.csv", encoding="ISO-8859-1")

Columns: InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, Country ([Kaggle](https://www.kaggle.com/datasets/carrie1/ecommerce-data?utm_source=chatgpt.com "E-Commerce Data"))

**Data Cleaning & Basics**

21.  Show:
    *   First 10 rows
    *   Shape
    *   Column data types
22.  Convert InvoiceDate to datetime and create:
    *   InvoiceYear
    *   InvoiceMonth
    *   InvoiceDay
23.  Remove rows where:
    *   Quantity <= 0 OR
    *   UnitPrice <= 0  
        Then report new shape.
24.  Check how many **unique customers** (CustomerID) and **unique products** (StockCode) exist.
25.  Create a new column TotalPrice = Quantity \* UnitPrice.
    *   Show the top 10 rows with InvoiceNo, StockCode, Quantity, UnitPrice, TotalPrice.

* * *

**Aggregations & Business Metrics**

26.  Compute **total revenue** of the entire dataset using TotalPrice.
27.  Find **top 10 countries** (excluding the main country, usually "United Kingdom") by total revenue.
28.  For each InvoiceNo, calculate:
    *   Number of distinct products
    *   Total quantity
    *   Invoice total price  
        (group by InvoiceNo and aggregate).
29.  For each StockCode, find:
    *   Total quantity sold
    *   Total revenue
    *   Number of invoices it appears in
30.  Identify the **top 10 products by revenue**.
    *   Show StockCode, Description, TotalRevenue.
31.  For each CustomerID, compute:
    *   Number of invoices
    *   Total quantity purchased
    *   Total revenue  
        Then find the **top 10 customers** by revenue.
32.  Perform a **monthly revenue trend**:
    *   Group by InvoiceYear and InvoiceMonth and sum TotalPrice.
    *   Create a DataFrame with columns: Year, Month, MonthlyRevenue.
33.  Identify the **month with maximum revenue** and **month with minimum revenue**.
34.  Compute **average order value (AOV)** = TotalRevenue / NumberOfInvoices per month.
35.  Create a **pivot table**:
    *   Index: Country
    *   Columns: InvoiceYear
    *   Values: total TotalPrice

* * *

**RFM-like Analysis & Extra**

36.  For each CustomerID, calculate:
    *   Recency: days since last purchase (assuming the last date in the dataset is “today”)
    *   Frequency: number of invoices
    *   Monetary: total revenue
37.  Using your RFM calculation, find the **top 5 most “valuable” customers** (highest monetary, low recency, high frequency).
38.  Find the **most commonly purchased product** (by total quantity) for each **country**.
    *   Hint: group by Country and StockCode, aggregate Quantity, then pick idxmax per country.
39.  Detect possible **returns**:
    *   Rows with Quantity < 0 often indicate returns.
    *   Calculate total quantity of returns and total revenue lost due to returns.
40.  Create a new column RevenueBucket:
    *   If TotalPrice < 100 → "Low"
    *   100 ≤ TotalPrice < 500 → "Medium"
    *   \>= 500 → "High"  
        Then count number of invoices (or lines) in each bucket.

* * *

**C. Daily Climate (Delhi)**

Assume:

import pandas as pd

df\_weather = pd.read\_csv("DailyDelhiClimateTrain.csv")

Columns typically: date, meantemp, humidity, wind\_speed, meanpressure ([Kaggle](https://www.kaggle.com/datasets/sumanthvrao/daily-climate-time-series-data?utm_source=chatgpt.com "Daily Climate time series data"))

**Time Series Basics**

41.  Convert date column to datetime and set it as the **index**.
    *   Sort the DataFrame by date and show the first 10 rows.
42.  Check for missing values in all columns.
    *   If any exist, decide a strategy: fillna with mean/median or forward-fill using ffill.
    *   Justify your choice in a comment.
43.  Show **summary statistics** (describe()) for all numeric columns.
44.  Resample the data **monthly** and compute:
    *   Average meantemp per month
    *   Average humidity per month
45.  Find the **hottest day** (max meantemp) and **coldest day** (min meantemp) in the dataset.

* * *

**Correlations & Rolling Windows**

46.  Calculate the **correlation matrix** between meantemp, humidity, wind\_speed, meanpressure.
    *   Which pair has the strongest correlation (positive or negative)?
47.  Create a **7-day rolling mean** of meantemp and store it in a new column meantemp\_rolling\_7d.
    *   Show first 15 rows with both meantemp and meantemp\_rolling\_7d.
48.  Similarly, create a **30-day rolling mean** of humidity.
    *   Compare average humidity in the first year vs last year (if multiple years exist).
49.  For each year, compute:
    *   Average meantemp
    *   Average meanpressure  
        and create a summary DataFrame with columns: year, avg\_temp, avg\_pressure.
50.  Create a new feature temp\_pressure\_ratio = meantemp / meanpressure.
    *   Find the **top 10 days** with highest temp\_pressure\_ratio.
    *   Comment if these correspond to very hot & low-pressure days.
