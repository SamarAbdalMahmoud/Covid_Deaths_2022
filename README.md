# Covid_Deaths_2022
Analysis reported COVID-19 deaths in Sudan, Egypt, Kenya and South Africa (2022)
# Question:
A public-health editor is preparing a dashboard about reported COVID-19 deaths in Sudan, Egypt, Kenya, and South Africa during 2022. He wants advice, which comparisons should we publish, and what should readers know when interpreting them?!
# Data and measure:
- *Source:* World Health Organization, via [Our World in Data](https://ourworldindata.org/covid-deaths) .
- *Chart used:* [Weekly confirmed COVID-19 deaths per million people](https://ourworldindata.org/grapher/covid?tab=line&time=2022-01-01..2022-12-31&facet=none&country=SDN~EGY~KEN~ZAF&v=1&csvType=filtered&useColumnShortNames=false&metric=deaths&interval=weekly&relative=relative) .
- *Original extract (unchanged):* [`original_data/`] (original) .
- *Workbook:* [`Covid_Deaths_2022.xlsx`] (Covid_Deaths_2022.xlsx) .
# Why this measure:
- *Per million people:* the four countries have very different population sizes, so raw counts would make larger countries look worse simply because they are larger.
- *Weekly:* daily figures show deaths on the day they were reported, not the day they occurred. Weekly totals smooth out reporting delays, and WHO collects these data weekly.
# Data preparation:
Decision |	Reason
1- Use only Friday \	Each daily row already holds the total of the previous 7 days.
2- Zero weeks kept \	From the data, we cannot know if there are zero deaths reported or no report submitted.
3- Sudan spike counted	\ There is one unusual week, more than half of Sudan's total was reported in it, likely a late batch.

