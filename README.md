# 🚦 Traffic Peaks in Saudi Cities

**When and where does traffic congestion peak in Saudi cities?**
A data analysis project using Excel, Power Query and Power BI on hourly TomTom traffic data for five Saudi cities (Jul – Dec 2023).

![Dashboard](dashboard.png)

## The question
- **Where?** Which of the five cities is most congested?
- **When (hour)?** At what time of day does each city peak?
- **When (day)?** Do weekdays and weekends differ, and which day is worst?

**Stakeholder:** Roads General Authority. The analysis supports deciding where and when to focus traffic-management resources.

## Data
| | |
|---|---|
| Dataset | Traffic Index in Saudi Arabia and Middle East |
| Source | TomTom Traffic Index, via [Kaggle](https://www.kaggle.com/datasets/majedalhulayel/traffic-index-in-saudi-arabia-and-middle-east) |
| Scope | Riyadh, Jeddah, Makkah, Madinah, Dammam · 7 Jul – 15 Dec 2023 |
| Size | 66,639 raw rows → 19,328 rows analysed |

## Process
1. **Excel:** inspected and cleaned the data (scope filter, common time period, city spellings, date/time split), with every step documented in a Cleaning Log sheet.
2. **Power Query:** set data types, added a Weekday/Weekend column and sort helpers.
3. **DAX:** built measures such as Avg Traffic Index, Busiest City, Peak Hour, Worst Day and Weekday vs Weekend %.
4. **Power BI:** built an interactive dashboard with KPI cards, a day × hour heatmap, hourly and city charts, and slicers.

## Key insights
1. **Riyadh is the most congested city:** its average index (24.3) is 1.6× Jeddah’s (15.4).
2. **Traffic peaks at 5–6 PM:** Riyadh reaches 50.5 at 5 PM, about double its daily average. Makkah and Madinah peak later, around 9 PM.
3. **Weekdays are 44% busier than weekends:** Thursday is the worst day and Friday the lightest.

## Recommendation
Stagger end-of-work hours in Riyadh, Sunday to Thursday, starting with Thursday, to spread the 4–7 PM peak.

## Limitations
Five months of data only, many zero readings in Makkah and Madinah, and the index measures congestion relative to each city’s free flow, not traffic volume.

## Files
| File | Content |
|---|---|
| `Eman_Data.xlsx` | Cleaned data with Raw, Clean, Cleaning Log, Data Dictionary and Source sheets |
| `Eman_Dashboard.pbix` | Power BI dashboard |
| `Eman_Presentation.pdf` | Project presentation |
| `dashboard.png` | Dashboard screenshot |

## Tools
Microsoft Excel · Power Query · Power BI Desktop · DAX

---
Eman Almowallad · Data Science, Umm Al-Qura University
