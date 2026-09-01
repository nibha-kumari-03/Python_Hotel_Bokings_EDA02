# Hotel Bookings EDA

> Exploratory Data Analysis on hotel booking data to uncover trends in cancellations, pricing, guest behavior, and demand patterns.

## Project Overview
This project analyzes a hotel booking dataset (City Hotel vs. Resort Hotel) to understand booking patterns, cancellation behavior, revenue trends, and guest preferences. The notebook walks through data cleaning, handling missing values, and answering 20+ business questions using pandas, along with visualizations built with matplotlib and seaborn.

## Dataset
- **Source:** `EDA02_hotel_bookings.csv` (Kaggle — Hotel Booking Demand dataset)
- **Records:** ~119,000 bookings across two hotel types (City Hotel, Resort Hotel)
- **Key columns:** `hotel`, `is_canceled`, `lead_time`, `arrival_date_month`, `adr` (average daily rate), `country`, `market_segment`, `distribution_channel`, `reserved_room_type`, `is_repeated_guest`

## Data Cleaning
- Filled missing values in `children` (median) and `country` (mode); missing `agent` values set to 0
- Dropped the `company` column due to excessive missing data
- Converted `reservation_status_date` to datetime and fixed data types for `children`/`agent`
- Removed duplicate rows and invalid records (negative ADR, bookings with zero guests)
- Renamed `is_canceled` to `is_cancelled` for clarity
- Reset index after cleaning


## Key Insights
- City Hotels received more bookings than Resort Hotels but also had a higher cancellation rate (30.1% vs. 23.5%)
- Average lead time was ~80 days; cancelled bookings had notably longer lead times (105.7 vs. 70.2 days)
- August was both the busiest month for arrivals and the highest revenue-generating month
- Portugal (PRT) accounted for the highest number of bookings by country
- ADR rose consistently year over year (92.37 in 2015 → 118.93 in 2017)
- Guests with more special requests tended to pay a higher ADR
- Only 8.3% of guests requested parking, and new guests stayed longer on average than repeat guests

## Skills Demonstrated
Data Cleaning: Handling missing values (median/mode imputation), removing duplicates, fixing data types, filtering invalid records
Exploratory Data Analysis (EDA): Framing business questions and answering them with pandas groupby, aggregation, and value counts
Data Visualization: Creating bar charts, scatter plots, and box plots with matplotlib and seaborn to communicate trends
Insight Generation: Translating statistical outputs into clear, business-relevant conclusions
Python Programming: Working with pandas DataFrames, NumPy, and Jupyter Notebook workflows

## Tech Stack
- Python
- pandas, numpy
- matplotlib, seaborn
- Jupyter Notebook

## Project Structure
```
├── EDA02_hotel_bookings.ipynb   
├── Hotel_Bookings.csv     
└── README.md
```

## Future Improvements
- Build a predictive model to estimate cancellation likelihood
- Add interactive dashboards (e.g., Plotly/Streamlit) for the key metrics
- Segment analysis by customer type and seasonality

## Acknowledgments
Dataset sourced from Kaggle: Hotel Booking Demand.
