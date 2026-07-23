# 📊 Multi-Channel Marketing Performance Analysis
A comprehensive analysis of paid marketing performance across Facebook, Instagram, and Pinterest — covering spend, impressions, conversions, ROAS, and engagement across cities, devices, ad types, and time — to identify where budget is working hardest and where it's being wasted.

---

# 📋 Project Requirements
The analysis was performed on campaign-level data collected across three ad channels (Facebook, Instagram, Pinterest), each broken down by city, device, ad type, and campaign date.

- **Data Cleaning:** Consolidated per-channel exports into a single fact table with consistent columns and types.

- **Data Integration:** Combined channel data with a city reference table (location, latitude/longitude) and a calendar table for time intelligence.

- **Analytical Readiness:** Prepared metrics for spend, impressions, conversions, conversion value, ROAS, CPM, CPA, CPC, and ad engagement (likes, shares, comments).

- **Dashboarding:** Built pivot-based dashboards to explore performance by channel, city, device, ad type, and month/season.

---

## ❗Problem Statement
Marketing spend is split across three channels without a clear, verified view of which channel, city, device, or ad type actually drives the best return. Some of the workbook's own pivot calculations (CPC, ROAS at grand-total level) were producing invalid, inflated numbers due to incorrect aggregation — masking the real performance picture. A clean, corrected view of the data is required to guide budget decisions.

---

## 🧐 Key Business Questions

- Which **channel delivers the best ROAS**, and is budget currently allocated to match?
- How does performance differ by **city** (Birmingham, London, Manchester), and is any city underperforming relative to its spend?
- Does **Desktop or Mobile** convert better, and should budget be weighted accordingly?
- Do **Discount or Collection** ad types drive more conversion value?
- Which **season** (Spring, Summer, Fall) delivers the strongest return, and is spend timed to match?
- Are the workbook's built-in **CPC and CPA measures** reliable, or do they need correcting before being used for decisions?

---

# 🛠️ Tools
- Excel (Power Pivot / Data Model)
- Power Query
- DAX
- PivotTables

---

# 🔗 Project Documentation

- [Data Flow Diagram](./Data%20flow%20diagram.pdf)
- [Integration Model](./integration%20model.pdf)
- [Measures](./Measures.md)
- [Insights](./Insights.md)
- [Recommendations](./Recommendations.md)
