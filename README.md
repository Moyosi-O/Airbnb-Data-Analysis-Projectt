# Airbnb Open Data: Exploratory Data Analysis (EDA)

An end-to-end exploratory data analysis of **102,599 Airbnb listings** across **26 features** using Python. This project focuses on data cleaning and answers key business questions around pricing patterns, room availability, host verification standards, and operational trends.

---

## Business Deliverables and Questions Answered

1. **Pricing and Fee Patterns:** How do listing prices and service fees vary across neighbourhoods and room types, and are there major outliers?
2. **Inventory and Availability:** How are room types distributed across neighbourhoods, and does listing availability correlate with the number of reviews?
3. **Host Standards and Policies:** Do verified hosts receive better ratings or more reviews, and how do cancellation policies affect pricing and minimum stay requirements?
4. **Operations and Trends:** Do instant-bookable listings charge differently or require different minimum nights, and do newer properties show distinct pricing or review patterns compared to older ones?

---

## Tech Stack and Libraries

* **Language:** Python 3
* **Data Manipulation & Analysis:** Pandas, NumPy
* **Data Visualization:** Matplotlib, Seaborn

---

##  Data Cleaning and Methodology

Every cleaning decision was guided by domain logic to preserve data integrity (retaining over **99%** of the dataset):

* **Feature Selection:** Dropped redundant or non-essential columns (`country`, `country code`, `last review`, `reviews per month`, `house_rules`, and `license`).
* **Handling Critical Missing Identifiers:** Dropped rows missing unique property-specific attributes (`NAME`, `host name`, `neighbourhood group`, `neighbourhood`, `lat`, `long`, `cancellation_policy`, and `Construction year`), accounting for only **0.93%** of total rows.
* **String Standardisation:** Stripped `$` and `,` characters from `price` and `service fee` and cast both columns to `float`.
* **Context-Aware Imputation:**
  * **Prices & Service Fees:** Imputed missing values using the **group mean** stratified by both `neighbourhood` and `room type` to accurately reflect local market rates.
  * **Minimum Nights:** Imputed missing values using the **median** grouped by `room type`.
  * **Reviews & Ratings:** Filled missing `number of reviews` with `0`. For listings with reviews, missing `review rate number` values were filled with the dataset mean; listings with zero reviews were assigned a `0.0` rating.
  * **Boolean & Host Fields:** Mapped missing `host_identity_verified` and `instant_bookable` entries to `False`, and calculated missing `calculated host listings count` values directly from `host id` frequencies.
  * **Availability Capping:** Imputed missing `availability 365` values with the median and capped outliers exceeding `365` days at `365`.

---

##  Reusable Analysis Functions

To make the notebook interactive and modular, two custom lookup functions were built:

* `give_data(name, roomtype)`: Returns skewness, mean, median, min, and max statistics alongside side-by-side price and service fee histograms for any neighbourhood and room type combination.
* `dist_roomtype(name, roomtype)`: Queries the exact listing count for a given room type within a specific neighbourhood.

---

##  Key Insights & Findings

* **Pricing & Market Segmentation:** Overall listing prices are evenly distributed without extreme skew. Segmenting median neighborhood/room-type prices into five tiers (*Lower Class* through *Upper Class*) highlights clear geographic pricing brackets.
* **Availability vs. Reviews:** A scatter plot and correlation check (`r = 0.11`) reveal virtually no linear relationship between a listing's yearly availability (`availability 365`) and the total number of reviews it receives.
* **Host Verification & Policies:** Host verification status shows no meaningful impact on average review ratings or review volume. Similarly, strictness of `cancellation_policy` does not substantially alter average pricing or minimum stay requirements.
* **Operational & Property Age Trends:** Whether a listing is `instant_bookable` has minimal effect on nightly rates or minimum nights. Grouping properties by `Construction year` (`2002–2009`, `2009–2015`, `2015–2022`) also shows that property age has little to no effect on pricing, review scores, or review counts.

---
## Dataset
* **Source:** (https://media.geeksforgeeks.org/wp-content/uploads/20240729174527/Airbnb_Open_Data.csv) [named Airbnb_Open_Data (1).csv]
* **File Size / Dimensions:** ~102,599 rows × 26 columns
---

##  Repository Structure

```text
├── Project3.ipynb              # Main Jupyter Notebook with full cleaning, markdown reasoning, and visualisations

└── README.md                   # Project documentation
