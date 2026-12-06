# Covid_Deaths_2022
Analysis of reported COVID-19 deaths in Sudan, Egypt, Kenya and South Africa (2022)
# Question:
A public-health editor is preparing a dashboard about reported COVID-19 deaths in Sudan, Egypt, Kenya, and South Africa during 2022. He wants advice, which comparisons should we publish, and what should readers know when interpreting them?!
# Data and measure:
- *Source:* World Health Organization, via [Our World in Data](https://ourworldindata.org/covid-deaths) .
- *Chart used:* [Weekly confirmed COVID-19 deaths per million people](https://ourworldindata.org/grapher/covid?tab=line&time=2022-01-01..2022-12-31&facet=none&country=SDN~EGY~KEN~ZAF&v=1&csvType=filtered&useColumnShortNames=false&metric=deaths&interval=weekly&relative=relative) .
- *Original extract (unchanged):* [Covid_Deaths_2022/](Covid_Deaths_2022/), downloaded 3 December 2026
- *Workbook:* [[Covid_Deaths_2022.xlsx](Covid_Deaths_2022.xlsx)](https://github.com/SamarAbdalMahmoud/Covid_Deaths_2022/blob/main/Covid_Deaths_2022/Covid_Deaths_2022.xlsx)
# Why this measure:
- *Per million people:* the four countries have very different population sizes, so raw counts would make larger countries look worse simply because they are larger.
- *Weekly:* daily figures show deaths on the day they were reported, not the day they occurred. Weekly totals smooth out reporting delays, and WHO collects these data weekly.
# Data preparation:
Decision |	Reason

1- Use only Friday \	Each daily row already holds the total of the previous 7 days.

2- Zero weeks kept \	From the data, we cannot know if there are zero deaths reported or no report submitted.

3- Sudan spike counted	\ There is one unusual week, more than half of Sudan's total was reported in it, likely a late batch.
# Key findings:
- The early 2022 wave dominates the year in all four countries, reported deaths occurred in January–March (Egypt 85.7%, Kenya 86.9%, South Africa 77.1%, Sudan 94.4%).

- South Africa reported by far the highest death rate.

| Country | Deaths per million, 2022 | Zero weeks (of 52) |
|---|---|---|
| South Africa | 184.47 | 3 |
| Sudan | 33.55 | 13 |
| Egypt | 27.30 | 10 |
| Kenya | 5.75 | 27 |

- Sudan's total depends on one unusual week.
In the week ending 4 March 2022, Sudan reported **19.42** deaths per million, far above any other week of its year. This single week is **58%** of Sudan's 2022 total (19.42 ÷ 33.55). It looks like a late batch of reports rather than a real wave. Without it, Sudan's total would be 14.13 (33.55 − 19.42), *below* Egypt's 27.30, so the ranking of Sudan and Egypt depends on this one week, especially if some of it delayed form 2021.

- Gaps are common, especially in Kenya.
Kenya reported zero deaths in **27 of 52 weeks**, so its low total may partly reflect missing reports rather than fewer deaths.

# The Recommendations:
*Publish:*
- *The weekly trend chart*, comparing when deaths occurred. The early-2022 peak is consistent across all four countries and is the most reliable comparison.
- The 2022 totals per million with notes, not as a ranking.

*Avoid:*
- Ranking countries as "most" or "least" affected.

# Limitation:
These are *confirmed* deaths only. WHO and Our World in Data note that true COVID-19 deaths are likely higher because of limited testing, weak death registration and differences in how countries count deaths. This gap differs between countries, so differences between Sudan, Egypt, Kenya and South Africa may partly reflect reporting capacity rather than the real impact of the pandemic, and a low number should not be read as a mild epidemic.
