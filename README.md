
# Hotel Booking Cancellation Analysis and Prediction

## Problem
Booking cancellations can leave hotels with unsold rooms. This project explores what is linked to cancellations and predicts which bookings are at risk.

## Dataset
[Hotel Booking Demand](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand): 119,390 bookings from a City Hotel and a Resort Hotel, with arrivals from 2015 to 2017.

## Tools
Python, Pandas, NumPy, SQL (SQLite), Matplotlib, Seaborn, scikit-learn

## Steps
1. Data understanding and SQL queries
2. Exploratory data analysis
3. Data cleaning (missing values, duplicates, negative room rate)
4. Removal of columns that may change after booking
5. Model comparison: Logistic Regression, Decision Tree, Random Forest
6. Final test on 2017 bookings

## Key Findings
These come from the raw data, before removing duplicates.
- 37% of bookings were cancelled.
- City Hotel cancellations (41.7%) were higher than Resort Hotel (27.8%).
- Cancellation rose with lead time, from 6.8% (same day) to 67.7% (over a year).
- Group bookings had a high cancellation rate (61%).
- Non-refundable bookings showed 99% cancellation, which needs a data audit.

## Model Results
Random Forest had the best validation F1-score. On 2017 bookings:

| Metric | Score |
|---|---|
| Recall | 77% |
| Precision | 51% |
| F1-score | 0.61 |
| ROC-AUC | 0.76 |

## Recommendations
- Send confirmation reminders for high-risk and long-lead bookings.
- Set clear confirmation deadlines for group bookings.
- Check non-refundable booking records before changing deposit policy.

## Limitations
- About half of the cancellation alerts are false.
- Some columns may still contain information added after booking.
- Earlier experiments included 2017 data, so the test is not completely unseen.
- Findings show associations, not causes.

## How to Run
1. Download the dataset and zip the CSV as `hotel data.zip`.
2. Open the notebook in Google Colab.
3. Upload the zip file.
4. Click **Runtime → Run all**.
