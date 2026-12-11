# Sample Selection Disclosure

## Sample flow
- **Raw panel:** 1152 country-years across 48 SSA economies (2000-2023).
- **Complete cases** on outcome, both exposures and controls: 114 country-years (13 countries; 9.9% of rows, 27.1% of countries).
- **Model estimation sample** after fixed-effect singleton removal: 107 country-years (11 countries).

## Why the sample shrinks
The binding constraint is `central_gov_debt_gdp` (WDI `GC.DOD.TOTL.GD.ZS`), with 11.6% coverage across the 48 SSA economies.

## Coverage by indicator

## Countries in the complete-case sample
- Botswana (BWA): 18 observations
- Mauritius (MUS): 16 observations
- Lesotho (LSO): 13 observations
- Malawi (MWI): 13 observations
- Zambia (ZMB): 11 observations
- South Africa (ZAF): 10 observations
- Eswatini (SWZ): 9 observations
- Mozambique (MOZ): 8 observations
- Burkina Faso (BFA): 6 observations
- Uganda (UGA): 6 observations
- Congo, Rep. (COG): 2 observations
- Namibia (NAM): 1 observations
- Seychelles (SYC): 1 observations

## Interpretation
The two-way FE estimates describe the **11 economies with complete fiscal accounts**, not Sub-Saharan Africa as a whole. `specification_comparison.csv` reports alternative specifications that relax the completeness requirement (debt-only, interest-only, controls-only).