# Bidara Inventory Allocation

**Forecasts January demand for 8 products in 12 states, then decides how to share stock the company can't fully deliver.**

**Case study with a what-if tool:** <https://syedahafsa135.github.io/projects/bidara-allocation.html>

![Share of demand supplied by state, Solver's plan vs the fair plan](images/fill-rate-by-state.png)

*Solver's best plan gave states anywhere from 50% to 94% of their demand. The fair plan gives every state 79 to 80% for the same revenue.*

## The problem

Bidara Enterprise sells 8 bidara products through agents in 12 states and 49 cities. For January 2023 it can deliver only 80% of the demand it expects, and it has only 90% of each product's demand in stock. So it has to choose what to send where. The goal is to earn the most revenue while serving every market fairly.

## Context

A project for TTTU6314 Business Intelligence and Analytics at UKM. I did all the work in this repo: the data preparation, the sales analysis, the forecast, the optimisation model, the scenarios, the fair plan and the dashboard.

## What I did

1. **Data.** I combined four years of sales (2019 to 2022) into one clean table of 54,144 records and checked it.
2. **Sales analysis.** I looked at trends by product, state, city, agent and month. Sales grew from RM13.30 million in 2019 to RM16.56 million in 2021, then dipped in 2022.
3. **Forecast.** I tested 6 forecasting methods on every month of 2022 and chose the average of the last 3 months (7.2% average error).
4. **Optimisation.** An integer model in Excel Solver decides 96 quantities: 8 products in 12 states. It sends at most 80% of total demand and 90% of each product, gives every market at least 50%, and never sends more than a market wants.
5. **Testing.** I ran 6 what-if scenarios on the planning limits and a test with 10% lower demand.
6. **Fairness.** I built a fair version of the plan that shares each product in proportion to demand.
7. **Level of detail.** Planning by city needs 392 decisions, more than Solver's limit of 200. Its forecast error is higher (8.7%) and its revenue almost the same (RM1,185,882), so I planned by state.

![Forecast error by method](images/forecast-error.png)

*January is not a reliable seasonal month, so methods that copy last year or past Januaries did worst. The 3-month and 6-month averages tied at about 7.2%. I chose the 3-month average because it follows recent changes fastest.*

## Key results

| Result | Value |
|---|---|
| Revenue from the plan | RM1,186,031 (87% of the most possible) |
| Units sent | 80,449, the full delivery capacity |
| Demand that can't be delivered | 20,113 units |
| Share of demand each state gets (fair plan) | 79 to 80% |
| Sales lost if demand is 10% lower | Fair plan: about RM200. Solver's plan: about RM83,000 |

![Share of each product's demand that is sent](images/share-by-product.png)

*The six higher-priced products are filled to their 90% stock limit. Minyak bidara gets 61% and Sabun buku bidara the 50% minimum, because each unit earns less.*

**What-if scenarios** (one planning limit changed at a time):

| Scenario | Revenue | Change vs main plan |
|---|---|---|
| Main plan (stock 90%, delivery 80%, minimum 50%) | RM1,186,031 | |
| S1 Stock limit 80% | RM1,089,805 | −RM96,226 |
| S2 Stock limit 100% | RM1,258,944 | +RM72,913 |
| S3 Delivery limit 70% | RM1,111,184 | −RM74,847 |
| S4 Delivery limit 90% | RM1,226,039 | +RM40,008 |
| S5 Minimum service 40% | RM1,188,599 | +RM2,568 |
| S6 Minimum service 60% | RM1,180,106 | −RM5,925 |

More stock adds more revenue than more delivery space, so stock is the first thing to look at for growth.

## Tools

Excel (Solver for integer programming, formulas, dashboard) and PowerPoint.

## The workbook

[`workbook/Bidara_Inventory_Model.xlsx`](workbook/Bidara_Inventory_Model.xlsx) (about 10 MB)

The `README` sheet lists every sheet. In short:

- **Data:** `Raw_2019` to `Raw_2022`, `Raw_Products`, `Raw_Agents`, `Products`, `Agents`, `Clean`, `Data_Checks`
- **Analysis:** `Analysis`, `Demand_Base`, `Findings_M1`
- **Forecast:** `Forecast`, `City_Share`, `City_Test`
- **Allocation:** `Control_Panel`, `Model`, `Solver_Answer_Report`, `Fair_Allocation`, `City_Allocation`, `Dashboard`
- **Testing:** `Scenarios`, `S1` to `S6`, `Demand_Test`
- **Proof:** `Evidence`

To run it again: make a copy, change one yellow cell in `Control_Panel`, then go to `Model` and click Data, Solver, Solve.

## Data note

The sales, product and agent data came with the course. Agent phone numbers have been removed from this copy.

## Limitations

- Sales stand for demand. If an agent ran out of stock, real demand was higher than the sales in the data.
- The data has prices but no costs, so the plan maximises revenue, not profit.
- Prices and agent locations are assumed to stay the same.
- The forecast covers January 2023 only and should be updated every month.
- The demand test is simple: every product and state changes by the same 10%.

## What I'd do next

Add product costs so the plan can maximise profit, and compare the cost of more stock with the cost of more delivery space before investing.

## Folder structure

```
bidara-inventory-allocation/
├── README.md
├── images/     charts of the forecast test and the allocation
└── workbook/   Bidara_Inventory_Model.xlsx
```

---

Author: Syeda Hafsa · [Portfolio](https://syedahafsa135.github.io/) · [LinkedIn](https://www.linkedin.com/in/syeda-hafsa-140324224)
