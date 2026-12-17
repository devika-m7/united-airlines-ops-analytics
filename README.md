# United Airlines Operations & Customer Experience Analytics

Analysis of United Airlines' on-time performance, cancellations, baggage handling and app reviews,
compared with Delta and American Airlines — with a focus on **data quality, metadata and documentation**.

## Data sources
| Data | Source | Period |
|---|---|---|
| Flight records (180,645 flights: UA, DL, AA) | US BTS on-time performance data via [Kaggle (3M-row sample)](https://www.kaggle.com/datasets/patrickzel/flight-delay-and-cancellation-dataset-2019-2023) | Jan–Aug 2023 |
| Mishandled baggage rates | US DOT Air Travel Consumer Report | Full year 2023 |
| App reviews (600 scraped, 512 after cleaning) | Google Play Store (United app), no usernames stored | Nov–Dec 2026 |

## What I did
1. **Data dictionary** – documented all 20 columns: meaning, data type, missing %, business rules and example data owners.
2. **Data quality checks** – 16 checks across uniqueness, validity, completeness, consistency and accuracy.
   - 0 duplicates; all delay causes sum exactly to arrival delay.
   - Separated values *missing by design* (e.g. delay causes only recorded for 15+ min delays) from real data issues.
   - Flagged 102 inconsistent cancelled rows and 29 extreme delays instead of deleting them.
3. **SQL analysis** (SQLite) – delays by airline, hub, month and time of day; delay root causes; joined with baggage data.
4. **Review analysis** – cleaned and categorized negative reviews using keyword rules, then validated and refined the rules by reading samples.

## Key findings
- **75%** of United's delay minutes were carrier or late-aircraft related; weather was only **4%**.
- United's evening flights were delayed **twice as often** as morning flights (34.6% vs 16.8%).
- **Newark** was United's most delayed hub (30.7%).
- United had the **highest cancellation rate** of the three airlines (1.88%); June cancellations were about 7× higher than in Jan–Mar.
- United mishandled **0.73%** of bags vs Delta's 0.47%.
- Top app complaint: **Booking/Payment (33.5% of negative reviews)**, including a recurring complaint about a credit card being required at check-in.

## Files
| File | Contents |
|---|---|
| `United_Data_Governance.xlsx` | Data dictionary, data quality report, findings |
| `united_airlines_data.py` | Full Python + SQL code |
| `data_dictionary.csv` | Column metadata |
| `review_categories.csv`, `negative_reviews_categorized.csv` | Review analysis results |
| `chart*.png` | Visualizations |

## Limitations
- Flight data is a 3M-row sample of BTS data, not every flight.
- Flight data (2023) and app reviews (2026) cover different periods, so they are compared by theme, not by month.
- Baggage data covers full-year 2023; flight data covers Jan–Aug 2023.

**Tools:** Python (Pandas, NumPy, Matplotlib), SQL (SQLite), Excel
