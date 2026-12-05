# EV Market & Range Analysis (Washington State)

## Problem
Which EV brands, segments and regions are driving adoption in Washington
State, and what does the recorded range data tell us?

## Data
Washington State Electric Vehicle Population dataset (data.wa.gov),
304,227 registered vehicles after cleaning.

## Approach
- Cleaned the data in Power Query: removed unused columns, removed rows
  with no county, and converted missing range values (recorded as 0) to null
- Built a Power BI dashboard: total EVs, BEV vs PHEV share, registrations
  by model year, top 10 makes, top 10 counties and average range by make

## Key Findings
1. Tesla accounts for 40.8% of all EV registrations (123,993 of 304,227),
   about six times the next brand, Chevrolet (20,326).
2. About 81% of registered vehicles are battery electric (BEV) and
   about 19% are plug-in hybrids (PHEV).
3. Adoption is concentrated: King County alone holds 47.9% of all
   registrations, and the top three counties (King, Snohomish, Pierce)
   hold 68.8%.
4. Registrations peaked with the 2023 model year (61,739 vehicles).
5. Among battery-electric vehicles with a recorded range, Tesla averages
   241 miles, Chevrolet 238 and Hyundai 224 (older model years only,
   see limitations).

## Data Limitations
- Electric range is recorded for 99-100% of vehicles up to model year 2020
  but only about 6-25% from 2021 onward, so overall only 34% of vehicles
  have a range. Range comparisons therefore describe older vehicles, not
  current lineups (for example, Ford's average reflects older models).
- The 2026 and 2027 model years are incomplete, so the registration trend
  is shown up to 2025.

## Recommendation
Adoption is concentrated in a few brands and a few counties, so growth
outside the Puget Sound area is the main open market. An OEM entering
Washington should target King, Snohomish and Pierce first, and price
against Tesla's lead in battery-electric vehicles. Washington's own
registry would also be far more useful for range analysis if range were
recorded for newer models.

## Dashboard Preview
![Dashboard](images/page1.png)

## Tools
Power BI, Power Query, Excel

See also: [EV Market Analysis in SQL](https://github.com/Ibrahimsheriff2404/ev-sql-analysis.git)
