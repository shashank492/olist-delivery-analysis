# Olist Delivery Delays vs Customer Reviews

## Business problem
Do late deliveries hurt customer reviews, and where should Olist fix delivery first?

## Data
[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
Analysis covers 96,203 delivered orders, Jan 2017 to Aug 2018.

## Tools
Python (pandas), MySQL, Excel, Power BI

## Key findings
- 6.8% of orders were delivered late.
- Average review score: 4.29 on time vs 2.27 late.
- 1-star reviews: 6.6% on time vs 52.5% late.
- The late rate peaked at 19.0% in March 2018.
- RJ has high volume (12,310 orders) and a 12.1% late rate.
- Repeat purchase rate: 3.04% if the first order was on time, 2.46% if late.

## Recommendations
1. Fix delivery in RJ first, then BA, CE and MA.
2. Work with the 6 high-volume sellers with above-average late rates.
3. Alert on monthly late-rate jumps and add capacity before peaks.


## 📊 Power BI Dashboard Screenshots

### Dashboard 1
![Dashboard 1](screenshots/Screenshot%202026-12-31%20122016.png)

### Dashboard 2
![Dashboard 2](screenshots/Screenshot%202026-12-31%20122025.png)

### Dashboard 3
![Dashboard 3](screenshots/Screenshot%202026-12-31%20122034.png)




## Limitations
These are associations, not proof of cause. The data does not show why the Feb-Mar 2018 spike happened.
