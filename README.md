## 1. Project Overview

AtliQ is a hospitality chain with 25 properties (Luxury and Business) in Delhi, Mumbai, Hyderabad and Bangalore. This project turns raw booking data into a decision-ready view of **how much revenue the chain earns, how much it loses, and when and where demand rises and falls**.

**What was built**

| Layer | Deliverable |
|---|---|
| **MySQL** | Data validation, a cleaned `view_bookings` view, and the full KPI and analysis query set (`SQL_HOSPITALITY_22.sql`) |
| **Excel** | Power Pivot data model, pivot tables, slicers and a 2-sheet dashboard |
| **Tableau** | 28 worksheets combined into a 2-page dashboard: *Booking Performance* and *Weekly Performance* |
| **Power BI** | A 2-page report: *Booking Performance* and *Day Wise* |

**Headline result:** the chain realised **₹170.88 Cr** of **₹200.75 Cr** booked revenue. That leaves **₹29.88 Cr (14.9%) lost to cancellations**. Booked occupancy is **57.9%**, but only **40.6%** of room-nights end in an actual check-out.

---

## 2. Business Problem

Management has booking data but no single view of performance. The project answers these questions:

1. How much revenue is generated vs. actually realised, and **where is it leaking**?
2. Which **cities, properties, room classes and booking platforms** drive revenue and which underperform?
3. How high are **cancellations and no-shows**, and do they differ by city or channel?
4. How well are rooms being used (**occupancy, RevPAR, ADR**)?
5. How does demand change **by weekday vs. weekend and week to week**?
6. What do **guest ratings** say about service quality, and where is it weakest?

---

## 3. Dataset Description

Source: five CSV files (star schema), covering **1 May 2022 – 31 Jul 2022 (92 days)** of check-ins.

```mermaid
erDiagram
    dim_hotels ||--o{ fact_bookings : property_id
    dim_hotels ||--o{ fact_aggregated_bookings : property_id
    dim_rooms  ||--o{ fact_bookings : "room_id = room_category"
    dim_rooms  ||--o{ fact_aggregated_bookings : "room_id = room_category"
    dim_date   ||--o{ fact_bookings : "date = check_in_date"
    dim_date   ||--o{ fact_aggregated_bookings : "date = check_in_date"
```

| Table | Rows | Grain | Key columns |
|---|---:|---|---|
| `fact_bookings` | 134,590 | One row per booking | `booking_id`, `property_id`, `booking_date`, `check_in_date`, `checkout_date`, `no_guests`, `room_category`, `booking_platform`, `ratings_given`, `booking_status`, `revenue_generated`, `revenue_realized` |
| `fact_aggregated_bookings` | 9,200 | Property × check-in date × room category (25 × 92 × 4) | `successful_bookings`, `capacity` |
| `dim_hotels` | 25 | One row per property | `property_id`, `property_name`, `category` (Luxury/Business), `city` |
| `dim_rooms` | 4 | One row per room class | `room_id` → Standard, Elite, Premium, Presidential |
| `dim_date` | 92 | One row per day | `date`, `mmm yy`, `week no`, `day_type` (weekday/weekend) |

**Coverage:** 4 cities (Mumbai 8 properties, Bangalore 6, Hyderabad 6, Delhi 5), 7 booking platforms, 3 booking statuses (Checked Out 94,411 · Cancelled 33,420 · No Show 6,759). Revenue is assumed to be in INR.

---

## 4. Tools Used

| Tool | How it was used |
|---|---|
| **MySQL** | Import, validation, cleaning view, joins, KPI queries, window functions |
| **Microsoft Excel** | Power Pivot data model, DAX-style measures, pivot tables and charts, slicers |
| **Tableau** | Calculated fields (incl. `LOOKUP` table calculations for week-over-week change), 28 worksheets, 2 dashboards |
| **Power BI** | Data model, DAX measures, KPI cards, donut/bar/combo charts, slicers |
| **Python (pandas)** | Independent re-computation of the headline numbers in this README |

---

## 5. Data Cleaning Process

1. **Row-count reconciliation.** Counted rows in all five tables after import (`UNION ALL` summary) to confirm nothing was lost.
2. **Duplicate check.** `GROUP BY booking_id HAVING COUNT(*) > 1` returned **0 duplicates**.
3. **Referential integrity.** A `LEFT JOIN … WHERE h.property_id IS NULL` anti-join found **0 orphan** `property_id` values in the fact tables.
4. **Schema profiling.** `DESCRIBE` on every table to confirm data types before transforming.
5. **Date standardisation.** Dates arrived as text in two formats:
   - `fact_bookings`: `DD-MM-YYYY`
   - `dim_date` and `fact_aggregated_bookings`: `DD-Mon-YY`

   A view, `view_bookings`, converts the booking dates with `STR_TO_DATE`, and blank strings become `NULL`. The `DD-Mon-YY` columns are converted with `STR_TO_DATE(…, '%d-%b-%y')` in the joins. The mismatched formats were debugged with `LENGTH()` and test conversions before the date joins worked.
6. **Join design.** Joined the facts to the dimensions with `LEFT JOIN`, so no booking is dropped when a dimension row is missing. Two joined datasets were produced, one for bookings and one for aggregated capacity, and used in Excel, Tableau and Power BI.
7. **Missing ratings.** 77,907 ratings are `NULL`:
   - 40,179 are cancelled or no-show bookings. These guests never stayed, so they cannot rate.
   - 37,728 are checked-out guests who did not leave a rating.

   They are kept as `NULL` and **not** set to 0, so `AVG()` only uses real ratings (56,683).
8. **Logical validation.** Checked and found no violations of these rules:
   - `revenue_realized ≤ revenue_generated`
   - `checkout_date ≥ check_in_date`
   - `booking_date ≤ check_in_date`
   - `successful_bookings ≤ capacity`, and `capacity > 0`
   - positive guest counts and revenue
9. **Week definition.** Weeks run Sunday to Saturday from 1 May 2022 (`FLOOR(DATEDIFF(date,'2022-05-01')/7)+1`). **W14 contains only 31 Jul** (a single day), so it is excluded from week-over-week comparisons.

---

## 6. SQL Techniques Used

| Technique | Where it is used |
|---|---|
| **Aggregate functions** (`COUNT`, `SUM`, `AVG`, `ROUND`) | Every KPI query |
| **Conditional aggregation** (`SUM(CASE WHEN …)`) | Checked-out, cancelled and no-show counts and rates |
| **Views** (`CREATE OR REPLACE VIEW`) | `view_bookings`, a reusable clean layer over the raw table |
| **Date functions** (`STR_TO_DATE`, `DATE_FORMAT`, `YEARWEEK`, `DAYNAME`, `DATEDIFF`) | Cleaning, week bucketing, weekday names |
| **CTEs** (`WITH …`) | RevPAR by city, daily occupancy, DBRN/DSRN/DURN, weekly revenue and occupancy |
| **Pre-aggregation before joining** | Revenue (booking grain) and capacity (property-day grain) are summed in separate CTEs *then* joined, which avoids double counting from a fan-out join |
| **Window functions** (`LAG() OVER (ORDER BY …)`) | Week-over-week revenue change |
| **Joins** (`INNER`, `LEFT`, anti-join) | Star-schema joins, orphan-key detection |
| **Subqueries** | Share-of-total percentages (`COUNT(*) / (SELECT COUNT(*) …)`) |
| **`NULLIF` for safe division** | Every ratio, so a zero denominator gives `NULL`, not an error |
| **`UNION ALL`** | Row-count audit across all tables |
| **`GROUP BY … HAVING`** | Duplicate detection |
| **Top-N** (`ORDER BY … LIMIT 5`) | Top 5 properties by revenue leakage |
| **Derived dimensions** | Week number × weekday occupancy heat-map data |

---

## 7. KPI Definitions

| KPI | Definition | Value |
|---|---|---:|
| **Total Bookings** | `COUNT(booking_id)` | 134,590 |
| **Revenue Generated** | `SUM(revenue_generated)`, the value of all bookings at booking time | ₹200.75 Cr |
| **Revenue (Realised)** | `SUM(revenue_realized)`, what was actually earned | ₹170.88 Cr |
| **Revenue Leakage** | Revenue Generated − Revenue Realised | ₹29.88 Cr (14.9%) |
| **Realisation %** | Checked-out bookings ÷ Total bookings | 70.15% |
| **Cancellation %** | Cancelled bookings ÷ Total bookings | 24.83% |
| **No-Show %** | No-show bookings ÷ Total bookings | 5.02% |
| **Booked Occupancy %** | `SUM(successful_bookings) ÷ SUM(capacity)` | 57.87% |
| **Realised Occupancy %** | Checked-out bookings ÷ `SUM(capacity)` | 40.59% |
| **RevPAR** | Revenue Realised ÷ Capacity (available room-nights) | ₹7,347 |
| **ADR** | Revenue Realised ÷ Total bookings (Excel and Tableau dashboards) | ₹12,696 |
| **DBRN** (Daily Booked Room Nights) | Total bookings ÷ number of days (92) | 1,462.9 |
| **DSRN** (Daily Sellable Room Nights) | Total capacity ÷ number of days | 2,528.0 |
| **DURN** (Daily Utilised Room Nights) | Checked-out bookings ÷ number of days | 1,026.2 |
| **Average Rating** | `AVG(ratings_given)` (rated stays only) | 3.62 |
| **Week-over-Week %** | (This week − last week) ÷ last week, via `LAG()` / `LOOKUP()` | see Key Findings |

> **ADR note:** the SQL file divides realised revenue by *checked-out* bookings (₹18,099), while the Excel and Tableau dashboards divide by *all* bookings (₹12,696). See [Limitations](#11-limitations).

---

## 8. Dashboard Screenshots

> 📸 **Add your screenshots to an `images/` folder using the file names below.**

### Tableau
**Page 1: Booking Performance** (KPIs, city and platform mix, cancellations, ratings, top-5 leakage)
![Tableau - Booking Performance](images/tableau_booking_performance.png)

**Page 2: Weekly Performance** (weekly revenue and occupancy, week × day heat-map, WoW change)
![Tableau - Weekly Performance](images/tableau_weekly_performance.png)

### Power BI
**Page 1: Booking Performance**
![Power BI - Booking Performance](images/powerbi_booking_performance.png)

**Page 2: Day Wise**
![Power BI - Day Wise](images/powerbi_day_wise.png)

### Excel
**Sheet 1: Booking Performance and Leakage**
![Excel - Booking Performance](images/excel_booking_performance.png)

**Sheet 2: Weekly and Day-wise Fluctuations**
![Excel - Weekly and Day-wise](images/excel_weekly_daywise.png)

---

## 9. Key Findings

### Headline numbers
| Metric | Value |
|---|---:|
| Bookings | 134,590 |
| Revenue realised / generated | ₹170.88 Cr / ₹200.75 Cr |
| Revenue leakage | ₹29.88 Cr (14.9% of generated) |
| Checked out · Cancelled · No-show | 70.1% · 24.8% · 5.0% |
| Booked occupancy → realised occupancy | 57.9% → 40.6% |
| RevPAR | ₹7,347 |
| Average rating | 3.62 / 5 |

### 1. Revenue leakage comes entirely from cancellations
- 33,420 cancelled bookings were worth ₹49.80 Cr at booking time, but only 40% of that (₹19.92 Cr) was retained.
- That is a loss of **₹29.88 Cr, about ₹8,940 per cancelled booking**.
- No-shows are paid in full, so they add **₹0** to leakage.
- Cancellation sits at **~24.6–25.1% in every city** and **24.3–25.0% on every platform**. The problem is chain-wide, not tied to one market or channel.

### 2. Mumbai leads, but it is also the biggest leak
| City | Revenue (Cr) | Share | Booked Occ. | RevPAR | Revenue / booking | Avg rating |
|---|---:|---:|---:|---:|---:|---:|
| Mumbai | 66.86 | 39.1% | 57.9% | ₹8,907 | ₹15,387 | 3.65 |
| Bangalore | 42.04 | 24.6% | 55.8% | ₹7,323 | ₹13,131 | **3.41** |
| Hyderabad | 32.52 | 19.0% | 58.1% | **₹5,414** | **₹9,322** | 3.66 |
| Delhi | 29.45 | 17.2% | **60.6%** | ₹7,359 | ₹12,154 | **3.78** |

- Mumbai also has the most properties (8), so part of its lead is scale. It has **4 of the top-5 leakage properties**: Atliq Exotica #16559 (₹2.03 Cr), Atliq Palace #17563 (₹1.71 Cr), Atliq City #17560 (₹1.58 Cr) and Atliq Exotica #17559 (₹1.57 Cr).
- The fifth is Atliq Palace Delhi #16563 (₹1.61 Cr).
- **Delhi** has the highest occupancy but a below-average rate per booking. **Hyderabad** has the lowest RevPAR despite occupancy near the chain average, which points to a pricing and mix gap.

### 3. Weekends are full; weekdays are half empty
- Weekend booked occupancy is **73.6%** vs. **51.3%** on weekdays (a 22-point gap).
- Saturday (73.8%) and Sunday (73.3%) are the only strong days. Monday–Friday all sit at 51.2–51.4%.
- Weekdays still carry the larger revenue pool: ₹106.97 Cr from 65 weekdays vs. ₹63.91 Cr from 27 weekend days.

### 4. Demand swings in "soft weeks"
- Of the 13 full weeks, **5 (W3, W5, W8, W12, W13) are soft**. Booked occupancy falls to ~51% vs. ~62% in the other weeks, and weekly revenue drops from about ₹13.8–14.0 Cr to **₹11.4–11.6 Cr** (roughly −17% to −18% week over week).
- The dip hits **both day types**: in soft weeks, weekend occupancy is ~65% (vs. ~79% in normal weeks) and weekday occupancy is ~45% (vs. ~55%). So it is a genuine demand dip, not a weekday-mix effect.
- Month level is steadier: booked occupancy was 58.5% in May, 57.6% in June and 57.5% in July.

### 5. Higher room classes earn disproportionately more
| Room class | Share of bookings | Share of revenue | RevPAR | Booked Occ. |
|---|---:|---:|---:|---:|
| Presidential | 11.9% | **22.0%** | ₹13,882 | 59.2% |
| Premium | 22.7% | 27.0% | ₹8,706 | 57.6% |
| Elite | 36.8% | 32.8% | ₹6,520 | 57.6% |
| Standard | 28.6% | 18.1% | ₹4,661 | 57.9% |

- By hotel type, Business properties edge out Luxury on per-room metrics (RevPAR ₹7,498 vs. ₹7,256; occupancy 58.2% vs. 57.7%), while Luxury carries 62% of bookings.

### 6. Channels: "Others" dominates and direct is small
- **Others 40.9%**, MakeYourTrip 20.0%, Logtrip 11.0%, Direct Online 9.9%, Tripster 7.2%, Journey 6.0%, Direct Offline 5.0%.
- Direct channels (online + offline) are only **~15%** of bookings.
- Ratings and cancellation rates are almost identical across platforms, so channel choice does not change guest quality or cancellation behaviour in this data.

### 7. Guest satisfaction is mediocre and uneven
- Rating mix (56,683 rated stays): 5★ 34.4% · 4★ 17.0% · 3★ 31.0% · 2★ 11.4% · 1★ 6.2%. About **1 in 6 ratings (17.6%) is 1–2★**.
- By city, Bangalore (3.41) trails Delhi (3.78) by a wide margin.
- By property name, **Atliq Seasons (Mumbai, #17564) scores just 2.29** on 1,672 ratings, the lowest in the chain. Atliq Grands averages 3.10 across its four locations. Atliq Blu is the best at 3.96.
- Other low scorers are Atliq Exotica Hyderabad (2.33), Atliq Grands Bangalore (2.36) and Atliq Bay Mumbai (2.36).

---

## 10. Business Recommendations

| # | Finding | Recommendation | Impact indicator |
|---|---|---|---|
| 1 | ₹29.88 Cr leakage, all from cancellations; ~25% in every city and channel | Introduce **tiered cancellation fees** (higher closer to check-in), a deposit or non-refundable rate, and a cancel-and-rebook incentive. Because cancellation is uniform, fix the **policy**, not individual channels or cities | Each 1 pt of bookings kept ≈ 1,346 bookings × ₹8,940 ≈ **₹1.2 Cr** (upper bound, if the room is resold at the same value) |
| 2 | Weekdays at 51% vs. weekends at 74% | **Weekday demand play:** corporate and multi-night packages for Business hotels, midweek offers, and package deals bundled with weekend stays. **Yield-manage weekends:** higher rates and minimum-stay rules when occupancy is ~74% | Closing even a third of the weekday gap lifts weekday occupancy to ~59% |
| 3 | 5 of 13 weeks drop ~17% in revenue | Find the cause (events, holidays, competitor pricing, inventory allocation) and run **targeted promotions or dynamic pricing ahead of known soft weeks** | Soft weeks cost ~₹2.4 Cr each versus a normal week |
| 4 | Delhi is the fullest city at 60.6% but earns ₹12,154 per booking | **Test rate increases in Delhi**, where demand is strongest. In **Hyderabad** (₹9,322 per booking, lowest RevPAR) review the room-class mix and pricing | Rate lever without needing more occupancy |
| 5 | Presidential is 12% of bookings but 22% of revenue; Standard is 29% of bookings but 18% | **Upsell** Standard and Elite guests (upgrade offers at booking and check-in) | Shifts mix toward ₹13.9k RevPAR rooms |
| 6 | Direct channels are ~15% of bookings; "Others" is 41% and unattributed | Push **direct booking** (loyalty perks, member rates). Tag the "Others" bucket so the source can be analysed | Lower commission cost (commission data is needed to size it) |
| 7 | Ratings: Bangalore 3.41, Atliq Seasons 2.29, Atliq Grands 3.10; 17.6% of ratings are 1–2★ | **Service-quality audit** of the lowest-rated properties. Track rating alongside cancellation and revenue for each property monthly, and follow up with 1–2★ guests | Protects reputation and repeat business |
| 8 | Top-5 leakage properties are 4 in Mumbai plus Delhi Palace | Give those properties **cancellation-reduction targets** and review their booking-window mix | Focuses effort where ₹8.5 Cr of leakage sits |

---

## 11. Limitations

- **Short window:** only 3 months (May–Jul 2022), so no seasonality, year-over-year view or trend forecasting. W14 is a single day and is excluded from weekly comparisons.
- **Currency not stated:** revenue is assumed to be INR.
- **Revenue only:** there are no cost, commission or profit fields, so the project cannot compute GOP or net channel profitability. About 41% of bookings come from an unlabelled "others" platform.
- **Booked occupancy counts every booking made.** `successful_bookings` totals 134,590, the same as the number of booking rows, so it includes bookings that were later cancelled or no-showed. This is why booked occupancy (57.9%) is much higher than realised occupancy (40.6%).
- **Check-in-date attribution:** multi-night stays are counted on their check-in date only. Room-nights are not spread across the stay, so daily occupancy is an approximation.
- **Inconsistent ADR definition:** the SQL file uses checked-out bookings as the denominator (₹18,099); Excel and Tableau use all bookings (₹12,696). RevPAR and ADR both include cancellation-fee revenue in the numerator. The definitions should be aligned before comparing across tools.
- **Rule-like patterns:** every cancelled booking retains exactly 40% of its value, no-shows retain 100%, and cancellation is ~25% everywhere. This suggests the data is simulated or rule-driven, so segment-level cancellation drivers cannot be modelled. There is also no lead-time, price-plan or customer data.
- **Ratings bias:** only checked-out guests can rate, and 37,728 of them (40%) did not. Averages reflect responders only, and sample sizes differ by property.
- **Unexplained weekly dips:** there is no events, holidays or pricing data to explain the soft weeks.
- **Master-data quirks to verify with the source:**
  - `dim_date.day_type` contains the misspelt value `weekeday`.
  - Property 16559 (Atliq Exotica, Mumbai) sits in the Delhi ID series (165xx).
