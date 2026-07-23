# Recommendations — Multi-Channel Marketing Performance Analysis

## 1. Reallocate budget toward Pinterest
Pinterest returns **22.5x ROAS** on just 17% of total spend, while Facebook returns only **5.8x** on the largest share of spend (44%). Shift a portion of Facebook's budget toward Pinterest — even a modest 15–20% reallocation could lift blended ROAS without increasing total spend.

## 2. Treat Facebook as an engagement/awareness channel, not a conversion channel
Facebook drives the most likes, shares, and comments (295K engagements) but converts that attention least efficiently into revenue. Consider repositioning Facebook spend toward top-of-funnel awareness goals and retargeting engaged users through Pinterest or Instagram, rather than expecting it to carry conversion targets directly.

## 3. Prioritize Desktop placements where budget is constrained
Desktop outperforms Mobile on conversion value across all three channels (e.g. +35% on Facebook, +22% on Instagram, +21% on Pinterest). If budget needs to be trimmed, cut Mobile placements first; if scaling, weight incremental spend toward Desktop inventory.

## 4. Lean further into Discount-style ads
Discount ads already generate 62% of conversion value against Collection ads' 38%, consistently across every channel and city. Test increasing the ratio of Discount-style creative, especially on Pinterest and Instagram where the gap is widest, and validate whether Collection ads justify their share of spend.

## 5. Front-load budget into Fall campaigns
Spend and conversion value both jump from September onward (Fall) versus a clear trough in June–August. Plan creative refreshes and budget increases to land in late August/early September so campaigns are ready to ride the seasonal demand curve rather than reacting to it mid-quarter.

## 6. Investigate the London underperformance
London trails both Birmingham and Manchester on conversion value (£532K vs £550K and £650K) despite comparable spend allocation. Audit London-specific targeting, creative, and audience overlap with the other two cities to identify whether this is a market-saturation issue or a targeting mismatch.

## 7. Fix the CPC/CPA reporting before sharing this dashboard further
The pivot's own "CPC" grand-total figure is mathematically invalid (it sums an already-averaged column instead of recalculating the rate). Replace it with a proper DAX measure — `DIVIDE([Total_Spend], SUM(FactTable[Clicks]))` — before this dashboard is used for decision-making, so stakeholders don't act on an inflated number.
