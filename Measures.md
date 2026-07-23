# Measures — Multi-Channel Marketing Performance Analysis

The measure **names** below were extracted directly from the workbook's Power Pivot data model (pivot cache metadata). The exact DAX syntax is stored in a compressed binary part of the file that isn't reliably recoverable as plain text, so the formulas shown are **reconstructed** from standard DAX patterns and cross-checked against the actual totals in the `Analysis` sheet. Confirm the exact syntax in Power Pivot → Manage Data Model before publishing this file.

## Base Aggregations

**Total_Impression**
```
Total_Impression = SUM(FactTable[Impressions])
```
Business logic: total ad impressions served across all channels/cities/dates in the current filter context.

**Total_Spend**
```
Total_Spend = SUM(FactTable[Spend, GBP])
```
Total media spend in GBP.

**Total_Conversions**
```
Total_Conversions = SUM(FactTable[Conversions])
```

**TotalConversionValue**
```
TotalConversionValue = SUM(FactTable[Total conversion value, GBP])
```

**TotalLikes / TotalShares / TotalComments**
```
TotalLikes    = SUM(FactTable[Likes (Reactions)])
TotalShares   = SUM(FactTable[Shares])
TotalComments = SUM(FactTable[Comments])
```

## Derived / Ratio Measures

**CPM** — cost per 1,000 impressions
```
CPM = DIVIDE([Total_Spend], [Total_Impression], 0) * 1000
```
Verified: 163,250.07 / 14,645,448.8 × 1000 = **£11.15**, matching the workbook's Grand Total CPM.

**CPC** — cost per click
```
CPC = DIVIDE([Total_Spend], SUM(FactTable[Clicks]), 0)
```

**ROAS** — return on ad spend
```
ROAS = DIVIDE([TotalConversionValue], [Total_Spend], 0)
```
Verified: 1,731,700.44 / 163,250.07 = **10.6x** overall.

**CPA** — cost per acquisition
```
CPA = DIVIDE([Total_Spend], [Total_Conversions], 0)
```
Verified: 163,250.07 / 40,252 = **£4.06**.

**AdEngagements**
```
AdEngagements = [TotalLikes] + [TotalShares] + [TotalComments]
```
Verified: 608,485 + 119,291 + 71,530.5 = **799,306.5**, matching the workbook exactly.

**AdEngagementRate**
```
AdEngagementRate = DIVIDE([AdEngagements], [Total_Impression], 0) * 100
```
Verified: 799,306.5 / 14,645,448.8 × 100 = **5.46%**, matching the workbook.

## Time-Intelligence Measures (Month-over-Month)

These rely on `Calendar[Date]` being marked as the model's date table.

**Previous-month snapshots**
```
PM_Impression   = CALCULATE([Total_Impression],  PREVIOUSMONTH(Calendar[Date]))
PM_spending     = CALCULATE([Total_Spend],       PREVIOUSMONTH(Calendar[Date]))
PM_ROAS         = CALCULATE([ROAS],              PREVIOUSMONTH(Calendar[Date]))
PM_AdEngagement = CALCULATE([AdEngagements],     PREVIOUSMONTH(Calendar[Date]))
PM_conversions  = CALCULATE([Total_Conversions], PREVIOUSMONTH(Calendar[Date]))
```

**Month-over-month % change**
```
MOM_imp        = DIVIDE([Total_Impression]  - [PM_Impression],   [PM_Impression],   0)
MOM_spending   = DIVIDE([Total_Spend]       - [PM_spending],     [PM_spending],     0)
MOM_ROAS       = DIVIDE([ROAS]              - [PM_ROAS],         [PM_ROAS],         0)
MOM_ADEng      = DIVIDE([AdEngagements]     - [PM_AdEngagement], [PM_AdEngagement], 0)
MOM_conversion = DIVIDE([Total_Conversions] - [PM_conversions],  [PM_conversions],  0)
```
Business logic: each `MOM_*` measure expresses growth/decline versus the prior month, used to drive the month-over-month trend visuals on the `OverView` dashboard tab.

## Dimension Tables Referenced
- `Calendar[Date]` — date dimension (also exposes Year, Quarter, Month, Day Of Week)
- `DimCity[CityKey]` — city dimension (City/Location, Latitude, Longitude)
