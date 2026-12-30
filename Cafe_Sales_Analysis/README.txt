Cafe Sales Analysis Project
============================

In this project, I analyzed a cafe sales dataset using Python in Jupyter Notebook. The main goal was to clean the raw data, check how the cafe is performing across items, categories, cities, and months, and create simple charts to understand the trends better.


About the Dataset
-----------------
- Raw file: cafe_sales - cafe_sales.csv
- Raw size: 520 rows and 9 columns
- Date range: January 2026 to November 2026 (247 unique dates)
- Cities covered: Surat, Ahmedabad, Vadodara, and Rajkot
- Order IDs: 1001 to 1500
- Cleaned output file: cafe_sales_cleaned.csv (500 rows and 11 columns)

Columns in the Dataset:
- order_id     : Unique ID for each order
- order_date   : Date when the order was placed
- item_name    : Name of the ordered item (10 menu items)
- category     : Item category (Snacks, Coffee, Tea, Dessert)
- quantity     : Number of units ordered
- unit_price   : Price of one unit (in Rs.)
- city         : City of the cafe branch
- payment_mode : Payment method (UPI, Card, Cash)
- rating       : Customer rating (1 to 5)
- total_amount : Added during analysis (quantity * unit_price)
- month        : Added during analysis (YYYY-MM format from order_date)

Data Issues Found in Raw Data:
- 20 duplicate rows
- Missing values:
  - quantity: 12 missing
  - city: 12 missing
  - payment_mode: 14 missing
  - rating: 14 missing
- Inconsistent city names: Same city appeared in different cases (for example Surat, surat, and SURAT), making it look like 12 cities instead of 4.
- Wrong data types: order_date was stored as text (object) and quantity was stored as float64.


Tools and Libraries Used
------------------------
- Python (3.13.5)
- Jupyter Notebook
- Pandas for loading, cleaning, and analyzing data
- NumPy for binning the rating histogram
- Matplotlib for creating and saving charts


Project Files
-------------
Cafe_Sales_Analysis_Project/
|-- Cafe_Sales_Analysis_Project.ipynb   (Main analysis notebook)
|-- cafe_sales - cafe_sales.csv         (Raw dataset)
|-- cafe_sales_cleaned.csv              (Cleaned dataset saved by the notebook)
|-- chart_1_top_items.png               (Top 5 items by quantity sold)
|-- chart_2_monthly_sales.png           (Month-by-month revenue trend)
|-- chart_3_payment_modes.png           (Payment mode share pie chart)
|-- chart_4_ratings.png                 (Customer rating distribution)
|-- README.md                           (Project documentation)


Steps Followed in the Notebook
------------------------------
1. Imported pandas, numpy, and matplotlib.pyplot.
2. Loaded cafe_sales - cafe_sales.csv and checked its shape (520 x 9).
3. Explored the dataset using head(), tail(), dtypes, and describe(include="all").
4. Checked missing values, duplicate rows, and unique values in text columns.
5. Cleaned the data:
   - Dropped 20 duplicate rows (bringing it down to 500 rows).
   - Converted order_date to datetime format.
   - Stripped extra spaces from text columns and converted city to title case (Surat, Ahmedabad, Vadodara, Rajkot).
   - Filled missing quantity and rating values with the median.
   - Filled missing city and payment_mode values with the mode.
   - Converted quantity to integer.
6. Added two new columns: total_amount and month.
7. Calculated overall sales numbers (total revenue, total orders, average order value).
8. Found the top 5 items by quantity sold and by revenue.
9. Compared revenue by category and by city.
10. Analyzed month-by-month revenue, payment mode usage, and average rating per item.
11. Plotted and saved 4 charts as PNG files.
12. Summarized the key findings and saved the cleaned dataset to cafe_sales_cleaned.csv.


Key Results
-----------
- Total Revenue: Rs. 171,000
- Total Unique Orders: 500
- Average Order Value: Rs. 342.0
- Best Sales Month: 2026-01 (Rs. 20,230)
- Lowest Sales Month: 2026-09 (Rs. 12,460)
- Highest Rated Item: Cold Coffee (3.74 / 5)
- Lowest Rated Item: Espresso (3.08 / 5)

Top 5 Items by Quantity Sold:
1. Green Tea    - 164
2. Paneer Wrap  - 142
3. Masala Chai  - 136
4. Brownie      - 136
5. Cold Coffee  - 134

Top 5 Items by Revenue:
1. Paneer Wrap  - Rs. 26,980
2. Cold Coffee  - Rs. 24,120
3. Cheesecake   - Rs. 20,020
4. Cappuccino   - Rs. 19,520
5. Brownie      - Rs. 17,680

Revenue by Category:
- Snacks  : Rs. 56,180
- Coffee  : Rs. 54,200
- Dessert : Rs. 37,700
- Tea     : Rs. 22,920

Revenue by City:
- Surat     : Rs. 51,320
- Ahmedabad : Rs. 45,910
- Vadodara  : Rs. 38,910
- Rajkot    : Rs. 34,860

Monthly Revenue (2026):
- 2026-01 : Rs. 20,230
- 2026-02 : Rs. 13,130
- 2026-03 : Rs. 18,160
- 2026-04 : Rs. 14,080
- 2026-05 : Rs. 14,170
- 2026-06 : Rs. 14,090
- 2026-07 : Rs. 13,940
- 2026-08 : Rs. 19,040
- 2026-09 : Rs. 12,460
- 2026-10 : Rs. 13,760
- 2026-11 : Rs. 17,940

Orders by Payment Mode:
- UPI  : 260 orders (52.0%)
- Card : 128 orders (25.6%)
- Cash : 112 orders (22.4%)

Average Rating by Item:
- Cold Coffee  : 3.74
- Masala Chai  : 3.48
- Paneer Wrap  : 3.47
- Brownie      : 3.45
- Cappuccino   : 3.41
- Cheesecake   : 3.40
- Green Tea    : 3.38
- French Fries : 3.23
- Veg Sandwich : 3.19
- Espresso     : 3.08


Visualizations
--------------
The notebook generates and saves four charts:
1. Top 5 Items by Quantity Sold (chart_1_top_items.png) - Horizontal bar chart showing Green Tea leads in units sold.
2. Month-by-Month Cafe Sales (chart_2_monthly_sales.png) - Line chart showing revenue changes from January to November 2026.
3. Orders by Payment Mode (chart_3_payment_modes.png) - Pie chart showing UPI is used for more than half of all orders.
4. Distribution of Customer Ratings (chart_4_ratings.png) - Histogram of customer ratings from 1 to 5.


Quick Takeaways
---------------
- Green Tea sells the most units (164), but Paneer Wrap earns the most revenue (Rs. 26,980) because of its higher unit price.
- Snacks (Rs. 56,180) and Coffee (Rs. 54,200) bring in most of the cafe's total revenue.
- Surat is the top-performing city (Rs. 51,320), while Rajkot has the lowest revenue (Rs. 34,860).
- Over half of the customers pay using UPI (52.0%), so keeping digital payments smooth is important.
- Espresso (3.08) and Veg Sandwich (3.19) have the lowest average ratings, so quality or taste improvements could be tested for those items.
- Sales dropped noticeably in September 2026 (Rs. 12,460), which could be a good month for small offers or combo deals.


How to Run This Project
-----------------------
1. Make sure Cafe_Sales_Analysis_Project.ipynb and cafe_sales - cafe_sales.csv are in the same folder.
2. Install the required libraries if you do not have them:
   pip install pandas numpy matplotlib jupyter
3. Start Jupyter Notebook:
   jupyter notebook
4. Open Cafe_Sales_Analysis_Project.ipynb and click Run All. It will display all tables and charts and also save the 4 PNG charts plus cafe_sales_cleaned.csv in the same folder.