# Woolworths Everyday Rewards – Loyalty KPI Analysis, Sydney Stores (Power BI)

> **Disclaimer:** This is a portfolio project built on **synthetic (fictional) data**. It is not affiliated with, endorsed by, or connected to Woolworths Group, and uses no real Woolworths customer or sales data. The Woolworths name is used only to describe the business scenario. No Woolworths logos or brand images are used.

![Dashboard overview](images/dashboard-overview.png)

## Business question

In this simulated scenario, the Everyday Rewards loyalty team for Woolworths' Sydney stores wants to know:

1. How engaged are members, and are they actually **redeeming** the points they earn?
2. Which **stores** drive the most points activity, and which are under-performing on redemption?
3. **How** do members prefer to redeem (shopping vouchers, fuel, travel points, donations)?
4. What can the marketing and loyalty team do to lift engagement?

## Dataset

| Item | Detail |
|---|---|
| Source | Synthetic data created for a mentored analytics project |
| Period | Calendar years 2023–2024 |
| Customers | 1,000 registered members |
| Transactions | 5,508 |
| Tables | Customers, Transactions, Stores, Redemptions *(confirm table names)* |

The dataset is fully synthetic: no real customer data is used, and all customer names are fictional.

## Tools and approach

- **Power Query** – cleaned and shaped raw files (data types, blanks, duplicates, date fields)
- **Data model** – star schema with fact (transactions) and dimension tables (customer, store, date)
- **DAX measures** – total points earned/redeemed, redemption %, store contribution %, redemption goal vs actual
- **Report design** – two pages:
  - **Loyalty KPI Dashboard** – program-wide KPIs, registration trend, points over time, top stores, redemption type, membership status
  - **Store drill-down** – drill-through to a single store (e.g. Bankstown) with redemption % vs goal, top earners/redeemers, and an auto-generated insight summary
- Interactive **year slicer** (2023 / 2024) and drill-through by store

## Key findings

| Metric | Value |
|---|---|
| Total points earned | **874K** |
| Total points redeemed | **42K** |
| Overall redemption rate | **~4.8%** |
| Total transacted amount | **$876K AUD** |
| Active members | **~88%** (remainder suspended) |

1. **Low redemption.** Only about 5% of earned points are redeemed. Members are collecting but not using their points, which builds up an unredeemed points balance and suggests weak perceived value.
2. **Western Sydney leads.** Parramatta, Campbelltown and Blacktown are the top stores by points earned, followed by Bondi and Hornsby.
3. **Shopping dominates redemption.** About 67% of redeemed points go to shopping discounts; fuel discounts, travel points and donations make up the rest.
4. **Bankstown beats target.** Bankstown's redemption rate is **5.07% vs a 4.79% goal (+5.7%)**. It contributes **9.35% of all points earned** and **9.88% of all points redeemed**, so its members redeem at a higher rate than average.
5. **Store quadrants.** The earned-vs-redeemed scatter plot splits stores into four groups against the average lines, showing which stores have high earning but low redemption (the best targets for campaigns).

## Recommendations

- **Lift redemption** with "points about to expire" reminders and bonus offers for first redemption, starting with high-earn / low-redeem stores.
- **Promote alternative rewards** (fuel and travel) to members who never redeem, as shopping discounts alone may not motivate them.
- **Re-engage suspended members** (~12%) with a win-back offer.
- **Replicate Bankstown's approach** across stores below the redemption goal.

## Repository contents

```
├── README.md
├── Woolworths_Loyalty_Dashboard.pbix   # Power BI report
├── data/                             # sample dataset (CSV / Excel)
└── images/                           # dashboard screenshots
```

## How to open

1. Download or clone this repository (green **Code** button → **Download ZIP**).
2. Install [Power BI Desktop](https://www.microsoft.com/power-bi/desktop) (free, Windows).
3. Open `Woolworths_Loyalty_Dashboard.pbix`.
4. If prompted, go to **Transform data → Data source settings** and point the source to the files in the `data/` folder.

## About me

**Preetha Sekar** – Junior Data Analyst, Sydney | Excel · SQL · Power BI · Python
[LinkedIn](https://www.linkedin.com/in/YOUR-PROFILE) · Open to junior and graduate data analyst roles in retail and financial services.
