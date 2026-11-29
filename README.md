# Swiggy Food Delivery Data Analysis

A Python exploratory analysis of 15,000 food delivery orders across 10 Indian cities, covering a full year (January to December 2025). It looks at what customers order and spend, how deliveries perform, and what shapes customer ratings, and it asks one question: **what drives delivery time and customer satisfaction, and where should Swiggy act first?**

![Average rating by delivery time](images/avg_rating_by_dt.png)

---

## Project overview

SapphireIQ is a data analytics consultancy, and Swiggy is the client in this case study. Swiggy handles a large volume of orders across several cities, customers expect faster deliveries, and competition keeps rising. Management wants a clear picture of ordering habits, food preferences, restaurant and city performance, peak ordering hours, and the factors behind delivery experience and ratings.

This project takes the order-level file, checks and prepares it, builds time-based features, and works through four objectives from the brief. It ends with findings, recommendations and an honest list of limitations.

A deliberate part of the project is honesty about the data. Cities, categories and weekdays come out very close to each other on almost every measure, and the notebook says so instead of forcing a ranking into a story.

## Repository structure

```
swiggy-food-delivery-analysis/
├── README.md
├── analysis/
│   └── swiggy_delivery_analysis.ipynb     Full analysis: preparation, features, four objectives, findings
├── data/
│   └── Swiggy Food Delivery Data Analysis.csv     Order-level dataset (15,000 rows)
├── images/                                Charts exported from the notebook
│   ├── aov_by_fc_city.png
│   ├── avg_dt_city.png
│   ├── avg_order_value_by_city.png
│   ├── avg_ot_by_ov_segments.png
│   ├── avg_rating_by_dt.png
│   ├── avg_rating_city_fc.png
│   ├── dist_of_order_status.png
│   ├── dist_of_pp.png
│   ├── dist_of_ratings.png
│   ├── hourwise_orders.png
│   ├── no_of_orders_by_dayofweek.png
│   ├── order_by_fc_tp.png
│   ├── order_value_by_fc.png
│   ├── orders_by_city.png
│   ├── orders_by_fc_city.png
│   └── relationship_bw_dt_rating.png
└── .gitignore
```

## Business questions

1. How much do customers typically spend, and which food categories, restaurants and cities receive the most orders?
2. How are ratings, payment methods and order status distributed?
3. Do order value, distance and delivery time affect each other, and does delivery time affect ratings?
4. Do cities, food categories and restaurants differ in order value, delivery time and ratings?
5. On which days, at which hours and in which time periods do orders arrive?
6. Where should Swiggy act first to improve delivery and customer satisfaction?

## Dataset

| Item | Detail |
|---|---|
| File | `data/Swiggy Food Delivery Data Analysis.csv` |
| Size | 15,000 orders, 15 columns, one row per order |
| Period | 1 January 2025 to 31 December 2025 |
| Coverage | 10 cities, 40 restaurants, 10 food categories, 12,981 distinct customers |
| Data quality | No missing values, no duplicate rows, every `Order_ID` is unique |

| Group | Columns |
|---|---|
| Identity | Order_ID, Customer_ID |
| Where and what | City, Restaurant_Name, Food_Category |
| When | Order_Date, Order_Time |
| Order | Order_Value, Payment_Method, Order_Status (Delivered, Cancelled, Returned), Discount, Delivery_Fee |
| Delivery | Delivery_Time, Distance_km |
| Satisfaction | Rating |

The file does not label units. Order value, discount and delivery fee are read as rupees and delivery time as minutes (values run from 12 to 90).

## Preparation and feature engineering

Full detail is in `analysis/swiggy_delivery_analysis.ipynb`.

- Checks nulls, duplicates, data types and summary statistics. Nothing needed removing or imputing, and every value falls in a plausible range, so all rows are kept.
- Order date and time are stored as text. They are combined into one `order_datetime` column, then year, month, day name, day of week, weekday or weekend flag and order hour are derived from it.
- Column names are converted to lowercase for consistency.
- Order value is split into four equal-sized bands (low, medium, high, premium) to compare delivery time across order sizes.
- Delivery time is grouped into five bands (under 30, 30 to 40, 40 to 50, 50 to 60, and 60 to 90 minutes) to show where ratings start to fall.
- Order hours are grouped into time periods (Morning, Lunch, Evening, Dinner) to compare food category demand through the day.

## Analysis walkthrough

### Objective 1: Overall order and customer patterns

North Indian, Biryani, South Indian and Chinese together take 53% of orders, and the ranking by order value is the same as the ranking by order count. Orders are spread almost evenly across the ten cities. Ratings cluster around 4.0, UPI is the most used payment method, and 93.9% of orders are delivered. The charts for city split, ratings, payments and order status are in the notebook.

![Order value and orders by food category](images/order_value_by_fc.png)

### Objective 2: Orders and delivery performance

Order value has no effect on delivery time. Average delivery time is almost identical across the four order value bands.

![Average delivery time by order value segment](images/avg_ot_by_ov_segments.png)

Average order value differs by only about 3% between the highest and lowest city. Delivery time and rating move in opposite directions. The scatter plot and band chart at the top of this README show the average rating falling steadily from 4.21 for deliveries under 30 minutes to 3.65 for deliveries over 60 minutes.

### Objective 3: Group comparisons

Cities, categories and restaurants are close on order value, delivery time and rating. Lucknow and Chennai have the longest average delivery times, but the whole range across cities is about one minute. North Indian and Biryani restaurants lead in every city by order count, and each restaurant belongs to a single food category. Average order value by food category and city ranges from Rs 546 to Rs 673, but each cell holds as few as 72 orders, so most of that spread is likely noise. The other comparison charts are in the notebook.

![Average order value by food category and city](images/aov_by_fc_city.png)

### Objective 4: Ordering trends

Orders start at 10:00, build steadily and peak at 20:00, with 52% of all orders placed from 19:00. Delivery takes noticeably longer in that window at the same average distance (see findings below). Days of the week are nearly even, and the food category mix barely changes between time periods.

![Orders by hour of the day](images/hourwise_orders.png)

## Key findings snapshot

All figures are calculated from the full dataset. P-values come from simple tests on the CSV, are unadjusted for multiple comparisons and are given for context only.

| Area | Finding |
|---|---|
| Spend | The median order is Rs 558 and the mean is Rs 612. The middle half of orders fall between Rs 400 and Rs 767, and the maximum is Rs 2,280. |
| Categories | North Indian (16.0% of orders), Biryani (13.2%), South Indian (12.0%) and Chinese (11.9%) lead. Continental (5.9%) and Healthy (6.3%) are smallest. |
| Restaurants and cities | Punjabi Tadka (634 orders), The Curry House (600) and Delhi Darbar (591) lead. Hyderabad has the most orders (1,574) and Chennai the fewest (1,462), consistent with an even split (p = 0.68). |
| Ratings, payments, status | Average rating is 3.99, and 53% of orders are rated 4.0 or higher. UPI is 41.8% of payments. 93.9% of orders are delivered, 4.7% cancelled and 1.5% returned. |
| Order value and delivery time | No relationship (r = 0.001). Average delivery time is 42.9 to 43.4 minutes across all four value bands. |
| Delivery time and rating | Moderate negative relationship (r = -0.39). Average rating by delivery band: 4.21 under 30 min, 4.09, 3.96, 3.83, then 3.65 for 60 to 90 min. The decline is steady, with no single cliff. The result is the same when only delivered orders are used. |
| What drives delivery time | Distance (r = 0.83), not order value. Distance also has a -0.33 correlation with rating. |
| Cities and categories | Differences in rating, order value and delivery time are small and not statistically significant (p between 0.43 and 0.97). Mumbai has the lowest average order value (Rs 599) and Chennai the highest (Rs 619). |
| Days and hours | Tuesday is busiest (2,207 orders) and Friday quietest (2,080), consistent with chance (p = 0.41). The peak hour is 20:00 with 1,886 orders. |
| Evening slowdown | Before 19:00 the average delivery takes 40.3 minutes. From 19:00 it takes 46.0 minutes at the same average distance (5.3 km), in every distance band. Ratings average 4.02 before 19:00 and 3.96 after. |
| Time periods | The category mix is nearly identical in every period. Pizza edges up at dinner (10.5% versus 8.8% in the morning). |
| Cancellations and returns | 6.1% of orders (917), worth about Rs 5.5 lakh. The rate is the same before and after 19:00 (6.2% versus 6.0%), so slow delivery does not explain it in this data. |

## Recommendations snapshot

| Recommendation | Strength of support |
|---|---|
| Add rider capacity from 19:00 to 23:59, where half of all orders arrive and deliveries run about 6 minutes slower | Data-backed |
| Shorten long-distance deliveries (orders over 7 km are 24% of orders, average about 62 minutes and are rated 3.76) | Data-backed |
| Manage deliveries over 60 minutes as a service failure (13% of orders, average rating 3.65) with alerts and proactive updates | Data-backed |
| Use one national playbook, because cities and categories do not differ meaningfully | Data-backed |
| Record a reason for every cancellation and return before acting on them | Data gap |
| Test off-peak incentives to move some evening demand earlier, as a controlled experiment | Reasoned, not measured |
| Capture rider availability and restaurant preparation time to explain the evening slowdown | Data gap |

## Limitations and biases

- **The data looks simulated.** Cities, categories and weekdays are unusually close to each other on orders, spend, delivery time and ratings. Confirm the source before presenting results as facts about Swiggy.
- **Association, not causation.** The data shows that evening deliveries are slower and slower deliveries are rated lower. It has no rider supply, weather or preparation time data, so it cannot say why.
- **One year, 15,000 orders.** Enough for the overall patterns, but thin for small cells such as one category in one city (as few as 72 orders).
- **Cancelled and returned orders carry delivery times and ratings,** which should not happen. They are kept in every analysis, and the delivery time and rating results are the same without them.
- **Time-period bands are imperfect.** No orders are placed before 10:00, so the "Late Night" band is empty and "Morning" covers 10:00 to 11:59 only. The time-of-day findings rest on the hourly chart and the 19:00 split.
- **Units are assumed.** Currency and time units are not labelled in the file.
- **Discount and delivery fee** were checked for patterns only. Delivery fee follows distance closely (r = 0.93) and discount is zero on 65% of orders, but their effect on demand or ratings was not analysed.
- **Many comparisons.** The p-values quoted are unadjusted and should be read as rough guides.

## How to run

```bash
git clone https://github.com/samarthgupta95/swiggy-food-delivery-analysis.git
cd swiggy-food-delivery-analysis
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook analysis/swiggy_delivery_analysis.ipynb
```

The notebook reads the CSV from the `data/` folder, so run it with `analysis/` as the working directory (opening it from Jupyter does this by default). Then use Run All.

## Tech stack

Python, pandas, NumPy, Matplotlib, Seaborn, Jupyter.

## Author

**Samarth Gupta**
GitHub: [github.com/samarthgupta95](https://github.com/samarthgupta95)