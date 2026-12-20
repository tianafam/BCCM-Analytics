Industry context: Business Council of Co-operatives and Mutuals (BCCM)
Tools: Microsoft Power BI, Power Query, Excel, data modelling and data visualisation
<img width="1376" height="772" alt="image" src="https://github.com/user-attachments/assets/937cd14d-89e4-4e24-8872-2ae588a500aa" />


Project overview
This university team project developed an interactive Power BI dashboard to support data exploration of Australia's co-operative and mutual enterprise (CME) sector. It brings together three complementary analytical perspectives:
1. Global benchmarking: Compare Australia's largest CMEs with international co-operatives and mutuals.
2. National market analysis: Examine the structure and changes of Australia's leading CMEs over time.
3. Care-sector decision support: Explore potential care needs, service availability and the existing care CME network to inform Care Together-related decisions.
The dashboard was developed for three stakeholder perspectives within the BCCM project. It is an academic project completed in an industry-client context, not employment at BCCM.

Dashboard 1 — Global view: WCM Top 300
Question: How does Australia's co-operative and mutual sector compare with the global sector, and which patterns merit further investigation?
The page, titled “Australia’s Co-operative and Mutual Sector in a Global Context, 2014–2023”, compares Australia's NME Top 100 with the World Cooperative Monitor (WCM) Top 300. It includes:
- Sector composition in Australia versus the WCM Top 300, including percentage-point differences.
- Australian representation among the WCM Top 300 by organisation count and turnover share over time.
- Country and sector exploration, including an organisation-level table.
- How consistently organisations appear in WCM rankings across years.
Analytical consideration: Ranking-based datasets describe the leading organisations in the chosen reports, not the entire CME population. Cross-country and cross-report comparisons need consistent definitions and careful interpretation.

Dashboard 2 — Australian view: NME Top 100
Question: What geographic, sectoral and organisation-level patterns are visible within Australia's leading CMEs?
The page, titled “Inside Australia’s Co-operative and Mutual Sector”, analyses BCCM NME Top 100 records, including:
- The number of listed organisations and gross turnover by state.
- Changes in economic activity / sector representation over time.
- Year-on-year turnover growth at organisation level.
- New entrants, exits and persistence in the Top 100 rankings.
- Organisation-level growth measures and interactive year/sector filters.
Analytical consideration: Changes in a Top 100 ranking do not necessarily reflect changes in the entire CME sector. Turnover comparisons can be affected by organisation size, sector composition and differences in reporting.

Dashboard 3 — Australian care needs & co-operative opportunities
Question: Where could BCCM investigate opportunities to strengthen existing care CMEs and support Care Together initiatives, in light of regional demand and service availability?
This page integrates care-related indicators and the distribution of care co-operatives and mutuals across Australia. It has three analytical components:
- Care demand signals — older population share and growth, NDIS participation rates, core-activity assistance needs and multiple long-term health conditions.
- Service availability — aged care service and occupancy measures, NDIS participant-to-provider pressure, disability CME presence, primary/allied health CME networks and GP workforce availability.
- Co-operative network — geographic distribution of listed care CMEs and the existing Care Together organisations, supporting exploration of potential partnerships, service coordination and workforce development.

Analytical consideration: These indicators are signals of possible demand and service pressure; they do not directly measure unmet need or patient waiting times. Sources use different reporting periods and geographies, so interpretations require caution.
Data and analytical methods
The project draws on BCCM National Mutual Economy (NME) data, World Cooperative Monitor (WCM) data and, for the care-sector page, publicly available indicators from sources such as ABS/Census, NDIS and AIHW.

Methods reflected in the dashboard and project documentation include:
- Multi-year data collection, source tracking and review of missing fields.
- Power Query cleaning and harmonisation of inconsistent categories, locations and formats.
- Power BI relationships, measures, interactive slicers and data visualisations.
- Use of shared geographic dimensions in care-related analysis.
- Preserving suppressed NDIS counts as missing values rather than interpreting them as zero.
