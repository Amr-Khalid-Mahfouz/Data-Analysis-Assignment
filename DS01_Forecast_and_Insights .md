### **1\) Section 8 — Q6 Sub-heading**

**Q6: What is the expected monthly total invoice over the next 6 months?**

Using the winning forecasting method (**Seasonal Naive × YoY Growth**), refit on all 36 historical months (Oct 2023 – Sep 2026\) with a full-year growth factor of **\+21.46%** (1.2146), total invoice revenue for **October 2026 – March 2027** is projected at **EGP 765,726** (averaging **EGP 127,621/month**), up **21.46%** from **EGP 630,419** in the same six-month period a year earlier (Oct 2025 – Mar 2026). Monthly forecasts range from seasonal lows of **EGP 105,094** in October 2026 and **EGP 106,060** in February 2027 to a peak of **EGP 151,586** in March 2027\.

### **2\) Section 9 — Forecast**

**9\. Forecast**

**Series Setup and Holdout Design**

Monthly `Total Invoice` revenue was aggregated from the cleaned dataset (1,175 unique job cards after removing 15 exact duplicates; total revenue \= **EGP 3,845,416**, matching the DAX measure total). Across the 36 months (Oct 2023 – Sep 2026), monthly revenue averaged **EGP 106,817** (median **EGP 95,366**, std dev **EGP 45,844**), ranging from **EGP 26,856** (Oct 2023\) to **EGP 209,082** (Jun 2026).

The first 30 months (Oct 2023 – Mar 2026\) served as the training set, and the last 6 months (Apr 2026 – Sep 2026\) were held out for out-of-sample accuracy testing

 (`Holdout? = Yes`). 

All forecasts, errors, accuracy metrics, and future projections in the `Forecast` sheet of the Excel model are formula-driven.

**Forecasting Methods Compared**

Because the available Excel version does not include the `FORECAST.ETS` function, three formula-compatible methods were implemented using training data only:

1. **Method 1 — Linear Trend:** Fits a straight-line trend to the 30 training months using linear regression in Excel and projects forward through the holdout period.  
2. **Method 2 — Seasonal Naive × YoY Growth:** Multiplies the same month from the prior year by the training year-over-year growth factor (`AVERAGE(Apr 2025–Mar 2026) / AVERAGE(Apr 2024–Mar 2025)` \= **1.2555**, or **\+25.55%**).  
3. **Method 3 — 3-Month Moving Average (Recursive):** Forecasts each holdout month using the average of the preceding three values (feeding forecasted values forward rather than actual holdout values to keep the test strictly out-of-sample).

**Holdout Accuracy Comparison (Apr 2026 – Sep 2026\)** 

| Method  | Method Name  | MAE (EGP)  | MAPE (%)  |
| :---- | :---- | :---- | :---- |
| Method 1 | Linear Trend  | 40,962.81  | 24.50%  |
| Method 2 | Seasonal Naive × YoY Growth  | 18,560.53  | 11.14%  |
| Method 3 | 3-Month Moving Average  | 61,173.67  | 33.99%  |

**Month-by-Month Holdout Breakdown (EGP)** 

| Month  | Actual  | M1: Linear Trend  | M2: Seasonal Naive × YoY  | M3: 3-Month MA  | M2 Abs % Error  |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 2026-04  | 93,703  | 131,479  | 86,271  | 106,786  | 7.93%  |
| 2026-05  | 145,146  | 133,800  | 143,486  | 106,302  | 1.14%  |
| 2026-06  | 209,082  | 136,199  | 226,416  | 112,629  | 8.29%  |
| 2026-07  | 184,259  | 138,520  | 182,906  | 108,572  | 0.73%  |
| 2026-08  | 208,548  | 140,918  | 241,443  | 109,168  | 15.77%  |
| 2026-09  | 153,718  | 143,316  | 103,029  | 110,123  | 32.98%  |

**Chosen Method and Justification**

**Seasonal Naive × YoY Growth (Method 2\)** was selected via formula (`INDEX`/`MATCH` on minimum MAPE) because it achieved the lowest error on both metrics:

* **MAE \= EGP 18,560.53**, which is **EGP 22,402 (54.7%) lower** than Linear Trend and **EGP 42,613 (69.7%) lower** than the 3-Month Moving Average.  
* **MAPE \= 11.14%**, less than half the error of Linear Trend (24.50%) and roughly one-third that of the 3-Month Moving Average (33.99%).

Both Linear Trend and the 3-Month Moving Average severely under-predicted the sharp June–August summer peak because they ignore recurring seasonality. Method 2 tracked May (1.14% error) and July (0.73% error) very closely; its single large error occurred in September 2026 (32.98%), when actual revenue surged **\+87.3% YoY** (from EGP 82,063 to EGP 153,718) due to higher volume (33 to 38 job cards) and a jump in average invoice size (EGP 2,487 to EGP 4,045) driven by major Engine and Body Work repairs.

**Next 6-Month Revenue Forecast (Oct 2026 – Mar 2027\)**

Refitting Method 2 on all 36 historical months yields a YoY growth factor of **1.2146 (+21.46%)** (`AVERAGE(Oct 2025–Sep 2026) / AVERAGE(Oct 2024–Sep 2025)`):

| Forecast Month  | Same Month Prior Year (EGP)  | Forecasted Revenue (EGP)  |
| :---- | :---- | :---- |
| 2026-10  | 86,523  | 105,094  |
| 2026-11  | 112,185  | 136,263  |
| 2026-12  | 111,353  | 135,253  |
| 2027-01  | 108,239  | 131,470  |
| 2027-02  | 87,319  | 106,060  |
| 2027-03  | 124,800  | 151,586  |
| Total (6 Months)  | 630,419  | 765,726  |

### **3\) Section 11 — Insights and Recommendations**

**11\. Insights and Recommendations**

**Key Insights**

1. **Extreme Summer Peak Concentration:** Across all three years, the summer quarter (**Jun–Aug**) averages **EGP 156,853/month** (47.6 jobs/month), which is **74.0% higher (1.74×)** than the remaining nine months (EGP 90,139/month; 27.7 jobs/month). Those three months alone generate **33.0%–38.7%** of total annual revenue (**33.0%** in Oct 2023–Sep 2024; **38.7%** in Oct 2024–Sep 2025; **37.0%** in Oct 2025–Sep 2026). By contrast, Oct–Mar averages only **EGP 83,100/month**—meaning the forecast period represents the network's off-peak capacity window.  
2. **Growth Is Driven by Volume, Not Ticket Size:** Comparing Oct 2025–Sep 2026 against Oct 2024–Sep 2025, total revenue grew **\+21.46%** (EGP 1,337,752 to EGP 1,624,875), driven almost entirely by a **\+19.19%** increase in job card volume (396 to 472 jobs). Average revenue per visit barely changed (**\+1.91%**, from EGP 3,378 to EGP 3,443), showing untapped upside in basket size per customer.  
3. **Spare Parts Drive Two-Thirds of Revenue:** Across the 1,175 job cards, **Parts Cost** totals **EGP 2,548,957 (66.29%)** compared with **Labor Cost** of **EGP 1,296,459 (33.71%)**, reaching **73.1%** in Brakes. Applying this historical mix to the 6-month forecast (**EGP 765,726**) implies roughly **EGP 507,566** in parts demand and **EGP 258,160** in labor revenue between Oct 2026 and Mar 2027\.  
4. **High-Value Revenue Concentration in Services and Brands:** Just two service categories—**Engine** (EGP 1,184,685; 30.8%) and **Body Work** (EGP 863,932; 22.5%)—produce **53.3%** of total revenue (EGP 2,048,617) from only **24.8%** of visits (291 jobs). Conversely, **Tyres** handles **43.1%** of all visits (506 jobs) at an average ticket of only **EGP 1,371** (18.0% of revenue). On the brand side, **Mercedes** contributes **10.8%** of total revenue (EGP 413,736) from just **6.0%** of visits (71 jobs), averaging **EGP 5,827/job**—more than double **Toyota** (EGP 2,688/job).

**Recommended Actions**   
**1.Smooth Seasonal Demand and Pre-Plan Summer Capacity *(tied to Insight 1\)*:** Launch off-peak preventive maintenance and pre-winter inspection promotions during **Oct–Mar** (targeting **Oct 2026** and **Feb 2027**, the lowest forecasted months at \~EGP 105k–106k) to monetize idle bay capacity. Begin technician overtime/shift planning by April 2027 ahead of the Jun–Aug surge, prioritizing **Dakahlia – Mit Ghamr (SC04)**, which handled the highest peak summer load in Jun–Aug 2026 (**63 jobs**, ahead of SC02's 48, SC01's 33, and SC03's 29).  
**2.Increase Average Ticket Size via Tyre-Visit Cross-Selling *(tied to Insights 2 & 4\)*:** Introduce a quick, free multi-point brake, suspension, and AC check for every high-frequency **Tyres** visit (506 jobs) to convert low-ticket customers (EGP 1,371 avg) into higher-value maintenance, brakes, or suspension work—driving ticket growth alongside volume growth.  
**3.Lock In Forecast-Based Spare Parts Procurement *(tied to Insight 3\)*:** Use the **EGP 507,566** implied parts demand for Oct 2026 – Mar 2027 to establish bulk-pricing agreements and safety stock thresholds for high-share categories (Brakes at 73.1% parts, Engine, Body Work, and Tyres), reducing stockout delays and shielding margins from spare-parts price inflation.  
**4.Build a Priority Retention Program for High-Value Repairs and Brands *(tied to Insight 4\)*:** Establish dedicated scheduling reminders, extended diagnostics, and priority parts sourcing for **Engine** and **Body Work** jobs as well as premium-brand vehicles (led by **Mercedes** at EGP 5,827/job), ensuring the highest-revenue bays never sit idle waiting on components.  
**Section 12 (AI Use Statement)** 

> Person 4 (Forecast and Insights): Used Gemini to guide Excel formula setup for the `Forecast` sheet (suggesting formula-compatible alternatives to `FORECAST.ETS`, including `Seasonal Naive × YoY Growth`, `Linear Trend`, and recursive `3-Month Moving Average`), troubleshoot the forecast chart layout/axis orientation, and assist in drafting the English text for Q6, Section 9, and Section 11\. All formulas, accuracy metrics, chart adjustments, and final values were applied and verified directly in Excel (`DS342_Models_Part4.xlsx`).

