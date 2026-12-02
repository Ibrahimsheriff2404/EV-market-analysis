# EV Market & Range Analysis (Washington State)

## Problem
Which EV brands and segments are driving adoption in Washington State,
and what does the recorded range data tell us?

## Data
Washington State Electric Vehicle Population dataset (data.wa.gov),
304,227 registered vehicles after cleaning.

## Approach
- Cleaned the data in Power Query: removed unused columns, removed rows
  with no county, and converted missing range values (recorded as 0) to null
- Built a Power BI dashboard: total EVs, BEV vs PHEV share, registrations
  by model year, top 10 makes, and average range by make

## Key Findings
1. Tesla accounts for 40.8% of all EV registrations (123,993 of 304,227).
2. About 81% of registered vehicles are battery electric (BEV) and
   about 19% are plug-in hybrids (PHEV).
3. Among battery-electric vehicles with a recorded range, Tesla averages
   241 miles, Chevrolet 238 and Hyundai 224.

## Data Limitations
Electric range is recorded for only about 34% of vehicles, mostly older
model years. Range comparisons reflect those vehicles only, so newer models
(for example, recent Fords) are underrepresented.

## Recommendation
[Add after the geography page is finished.]

## Dashboard Preview
![Dashboard](images/page1.png)

## Tools
Power BI, Power Query, Excel
