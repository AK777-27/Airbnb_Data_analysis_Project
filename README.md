# New York City Airbnb Listing Analysis

An end-to-end data analytics project exploring the New York City Airbnb listing market. The project uses **Python** for data cleaning and exploratory data analysis, **MySQL** for SQL-based business analysis, and **Power BI** to build an interactive four-page dashboard.

The analysis focuses on listing distribution, room and property types, pricing, availability, guest reviews, and host portfolio performance.

---

## Project Overview

Airbnb hosts operate in a market where location, property type, pricing, availability, and guest feedback all matter. This project analyzes NYC listing data to understand how listings are distributed across the five boroughs and to identify patterns that can support more informed listing and host-management decisions.

### Business Problem

Hosts and other market participants need a clear view of the local listing landscape. Without combining listing, pricing, availability, review, and host information, it can be difficult to compare similar properties, understand competition across neighbourhoods, or monitor portfolio performance.

### Project Objectives

- Analyze listing distribution across New York City's five boroughs.
- Compare room types and property types.
- Explore listing prices and minimum-night requirements.
- Examine availability, ratings, and review activity.
- Identify hosts with larger listing portfolios.
- Present the analysis through SQL queries and an interactive Power BI dashboard.

---

## Technologies Used

| Tool | Purpose |
|---|---|
| Python | Data inspection, cleaning, feature creation, and analysis |
| Pandas, NumPy | Data manipulation and numerical operations |
| Matplotlib, Seaborn | Exploratory data visualizations |
| MySQL | Querying the cleaned listing data |
| SQLAlchemy, PyMySQL | Connecting Python to MySQL and loading data |
| Power BI | Interactive dashboard and business reporting |
| Jupyter Notebook | Documenting the Python workflow |

---

## Dataset Description

The project uses the **New York City Airbnb listings 2024** dataset.

| Dataset stage | Rows | Columns |
|---|---:|---:|
| Raw dataset (`new_york_listings_2024.csv`) | 20,758 | 22 |
| Cleaned dataset (`AirBnB_cleaned.csv`) | 20,758 | 21 |

The cleaned dataset contains **12,449 unique hosts** and listing information such as:

- Listing and host identifiers
- Borough (`neighbourhood_group`) and neighbourhood
- Room type and derived property type
- Price and minimum nights
- Number of reviews and reviews per month
- Availability throughout the year
- Rating, bedrooms, beds, and extracted bath information
- License information

### Data Cleaning and Preparation (Python)

The notebook includes the following preparation steps:

1. Inspected the dataset shape, data types, descriptive statistics, missing values, duplicates, and categorical values.
2. Removed leading and trailing whitespace from text fields.
3. Converted `last_review` to a datetime field.
4. Replaced the text value `No rating` with a null value and converted `rating` to numeric.
5. Converted `Studio` in the `bedrooms` field to `0` and changed the field to an integer.
6. Created a `bath` field by extracting bath information from the listing `name`; unrecognized entries were labelled `Not Specified`.
7. Created `property_type` from the listing `name`.
8. Removed the original `name`, `host_name`, and `baths` fields after creating the required fields.
9. Used the Interquartile Range (IQR) method to identify potential numeric outliers. The notebook reports outliers; it does not automatically remove them.
10. Exported the prepared data to `AirBnB_cleaned.csv`.

The cleaned file contains no exact duplicate rows. The `rating` field has **3,752 missing values**, which are retained rather than filled with an assumed rating.

---

## Project Workflow

### 1. Data Analysis Using Python

The Jupyter Notebook covers data loading, profiling, cleaning, data type conversion, feature creation, missing-value checks, duplicate checks, IQR-based outlier analysis, and exploratory data analysis.

The visual analysis includes:

- Room type distribution
- Listings by neighbourhood group
- Top 10 hosts by number of listings
- Correlation heatmap for selected listing metrics

### 2. SQL Analysis Using MySQL

The cleaned dataset is loaded into the `airbnb` table in the `airbnb_database` database using SQLAlchemy and PyMySQL.

The SQL script contains 20 business-oriented queries, including:

- Total listings and unique hosts
- Average and median listing price
- Listings by room type and borough
- Top neighbourhoods by listing count
- High-priced and highly rated listings
- Reviews by neighbourhood group
- Hosts with the largest listing portfolios
- Listings with no reviews
- Room-type contribution to total listings
- Neighbourhoods with higher average listing prices

### 3. Power BI Dashboard

The Power BI report contains four pages:

| Page | Focus | Examples of analysis |
|---|---|---|
| **Overview** | Overall NYC listing market | KPI cards, listings by borough, room type, property type, median price by room type, and average rating |
| **Property** | Property and neighbourhood comparison | Listings by neighbourhood, license status, median price by borough, room-type mix, and map view |
| **Pricing & Availability** | Pricing and stay/availability patterns | Price bands, median price by property type and bedrooms, availability bands, and minimum-night categories |
| **Host performance** | Host portfolio and guest engagement | Top hosts by listings, reviews, ratings, host portfolio categories, and review activity |

The dashboard includes slicers to explore the data by relevant fields such as borough, neighbourhood, room type, property type, and rating category.

#### Dashboard Screenshots

Add exported screenshots from Power BI to an `images/` folder in your GitHub repository, then replace or uncomment the image references below.

<!-- Example: ![Overview Dashboard](images/overview.png) -->
<!-- Example: ![Property Dashboard](images/property.png) -->
<!-- Example: ![Pricing and Availability Dashboard](images/pricing-availability.png) -->
<!-- Example: ![Host Performance Dashboard](images/host-performance.png) -->

---

## Key Business Findings

The following findings are calculated from the cleaned CSV included with the project:

- **20,758 listings** are represented across the five NYC boroughs.
- **Manhattan has 8,038 listings** and **Brooklyn has 7,719**. Together, they account for approximately **75.9%** of the listings in this dataset.
- **Entire home/apartment** is the largest room-type category, with **11,549 listings (55.6%)**. Private rooms account for **8,804 listings (42.4%)**.
- The dataset contains **12,449 unique hosts**. The ten hosts with the most listings account for **945 listings**, or approximately **4.6%** of all records.
- The **median listing price is $125**, while the mean is approximately **$187.78**. The higher mean indicates that high-priced listings pull the average above the median.
- The average rating is approximately **4.73 out of 5** among listings with a recorded rating. Ratings are not available for every listing.
- The license field includes values such as `No License`, `Exempt`, and registration-style entries. These are dataset values and should not, by themselves, be treated as a legal compliance determination.

---

## Business Recommendations

- Compare prices with similar listings in the same borough, room type, and property category instead of relying only on city-wide averages.
- Use the median and price bands when benchmarking prices because the mean is affected by high-priced listings.
- Review availability and minimum-night patterns when evaluating listing configuration and booking flexibility.
- Monitor review volume, review frequency, and rating together to understand guest engagement; none of these measures alone proves occupancy or revenue.
- Track host portfolio size to identify multi-listing operators and compare their portfolios with the wider market.
- Validate license information against authoritative requirements before making regulatory or compliance decisions.

---

## Key Skills Demonstrated

- Data understanding and exploratory data analysis
- Data cleaning and data type conversion
- Feature creation and text extraction
- Missing-value and duplicate analysis
- IQR-based outlier detection
- SQL aggregations, filtering, grouping, CTEs, and window functions
- Python-to-MySQL data loading with SQLAlchemy
- Power BI KPI development, visual analytics, and interactive dashboard design
- Translating analytical results into business observations and recommendations

---

## How to Run the Project

### Python

1. Clone or download this repository.
2. Install the required packages:

   ```bash
   pip install pandas numpy matplotlib seaborn sqlalchemy pymysql jupyter
   ```

3. Open the notebook in Jupyter:

   ```bash
   jupyter notebook
   ```

4. Run `Python/airbnd.ipynb` from top to bottom. Keep the raw CSV in the location expected by the notebook, or update the file path in the data-loading cell.

### MySQL

1. Start your MySQL server and create the database:

   ```sql
   CREATE DATABASE airbnb_database;
   ```

2. Run the Python notebook's SQLAlchemy connection and data-loading steps. Enter your own MySQL password when prompted; do not commit credentials to GitHub.
3. Open `SQL/aiorbnb_sql.sql` in MySQL Workbench or another MySQL client and execute the queries.

### Power BI

Open `Power Bi/airbnb.pbix` using Power BI Desktop. When opening the report on another computer, update the data source path if Power BI asks you to locate the cleaned CSV.

---

## Repository Structure

```text
Airbnb-NYC-Listing-Analysis/
│
├── Dataset/
│   ├── new_york_listings_2024.csv
│   └── AirBnB_cleaned.csv
│
├── Python/
│   └── airbnd.ipynb
│
├── SQL/
│   └── aiorbnb_sql.sql
│
├── Power Bi/
│   └── airbnb.pbix
│
├── images/
│   ├── overview.png                 # Add dashboard screenshot
│   ├── property.png                 # Add dashboard screenshot
│   ├── pricing-availability.png     # Add dashboard screenshot
│   └── host-performance.png         # Add dashboard screenshot
│
└── README.md
```

---

## Limitations

- The analysis describes the listing records available in the supplied dataset; it should not be assumed to represent every Airbnb listing or current market conditions.
- Listing price and availability do not directly measure realized revenue, bookings, or occupancy.
- Some listings do not have a recorded rating. Missing ratings are not interpreted as poor ratings.
- License labels are presented as recorded in the dataset and require external validation before legal conclusions are drawn.

---

## Conclusion

This project brings together Python, MySQL, and Power BI to examine the NYC Airbnb listing market from multiple perspectives. The workflow moves from raw data inspection and cleaning to SQL analysis and a four-page interactive dashboard. The resulting analysis supports structured comparisons of neighbourhoods, property types, prices, availability, host portfolios, and guest engagement.

**Tools:** Python | MySQL | Power BI  
**Project:** NYC Airbnb Listing Analysis
