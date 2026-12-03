# Weekly confirmed COVID-19 deaths per million people - Data package

This data package contains the data that powers the chart ["Weekly confirmed COVID-19 deaths per million people"](https://ourworldindata.org/grapher/covid?tab=line&time=2022-01-01..2022-12-31&facet=none&country=SDN~EGY~KEN~ZAF&v=1&csvType=filtered&useColumnShortNames=false&metric=deaths&interval=weekly&relative=relative) on the Our World in Data website. It was downloaded on December 3, 2026.

### Active Filters

A filtered subset of the full data was downloaded. The following filters were applied:
- country: SDN, EGY, KEN, ZAF
- tab: line
- time: 2022-01-01..2022-12-31
- facet: none

## CSV structure

Each row is an observation for an entity (usually a country or region) at a timepoint.

- "Entity" — the name of the entity, e.g. "United States".
- "Code" — our internal entity code. For most countries this is the [ISO alpha-3](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-3) code, e.g. "USA"; historical and other non-standard entities get a custom code.
- "Year" or "Day" — the timepoint. Annual data has a "Year" column holding an integer year; otherwise a "Day" column holds a date string in the form "YYYY-MM-DD".
- The final column is the data column — the time series that powers the chart. Downloaded with the "full data" option it corresponds to the time series below; with "only selected data visible in the chart" it is transformed depending on the chart type, so the correspondence may be less direct.


## Metadata.json structure

The .metadata.json file contains metadata about the data package. The "charts" key contains information to recreate the chart, like the title, subtitle etc. The "columns" key contains information about each of the columns in the csv, like the unit, timespan covered, citation for the data etc.

## How we process data at Our World in Data

Our World in Data is almost never the original producer of the data - almost all of the data we use has been compiled by others. If you want to re-use data, it is your responsibility to ensure that you adhere to the sources' license and to credit them correctly. Please note that a single time series may have more than one source - e.g. when we stitch together data from different time periods by different producers or when we calculate per capita metrics using population data from a second source.

Preparing this data involves several processing steps. Depending on the data, this can include standardizing country names and world region definitions, converting units, calculating derived indicators such as per capita measures, as well as adding or adapting metadata such as the name or the description given to an indicator.
[Read about our data pipeline](https://docs.owid.io/projects/etl/).

## Detailed information about the data


### Weekly deaths per million people
Cumulative number of confirmed deaths over the previous week. Due to varying protocols and challenges in the attribution of the cause of death, the number of confirmed deaths may not accurately represent the true number of deaths caused by COVID-19.
Last updated: December 3, 2026  
Next expected update: January 2027  
Unit: deaths per million people  
Source: World Health Organization (2026); Population based on various sources (2024) – with minor processing by Our World in Data  

#### How to cite this data

World Health Organization (2026); Population based on various sources (2024) – with minor processing by Our World in Data

#### What you should know about this data
- The actual death toll from COVID-19 is likely to be higher than the number of confirmed deaths – this is due to limited testing, poorly functioning death registries, challenges in determining the cause of death, and disruptions during the pandemic. The difference between reported confirmed deaths and actual deaths varies between countries.
- [Excess mortality](https://ourworldindata.org/excess-mortality-covid) is a more comprehensive measure of the total mortality impact of the pandemic, compared to the number of confirmed COVID-19 deaths. This is because it captures not only confirmed deaths, but also COVID-19 deaths that were not accurately diagnosed.
- COVID-19 deaths may be recorded in different ways between countries (e.g., some countries may only count hospital deaths, whilst others also include deaths in homes).
- Data are presented by the date of reporting rather than symptom onset, and retrospective updates by countries can sometimes lead to sudden spikes or even negative values.
- WHO encourages weekly reporting to reduce inconsistencies in daily reporting frequencies across countries and help minimize the risk of misinterpreting periods of zero reporting as zero deaths.
- There are often large differences in the population size between countries. Therefore, to compare deaths between countries, it is more insightful to look at the number of confirmed deaths as a rate per million people.
- We provide more detail on these points in [Deaths from COVID-19: background](https://ourworldindata.org/covid-deaths#deaths-from-covid-19-background).

#### Notes on our processing step for this indicator
This indicator is estimated by normalizing by population. We have used daily population estimates, which leads to changes in the denominator between datapoints from different days. For instance, the denominator for January 1st will be different to the one on January 2nd.


## Sources

These are the sources behind the data in this package. Each time series above names the ones it draws on in its citation.

### World Health Organization – COVID-19 Dashboard

Daily COVID-19 cases and deaths by date reported to WHO.

From the 31 December 2019 to the 21 March 2020, WHO collected the numbers of confirmed COVID-19 cases and deaths through official communications under the International Health Regulations (IHR, 2005), complemented by monitoring the official ministries of health websites and social media accounts. Since 22 March 2020, global data is compiled through WHO region-specific dashboards, and/or aggregate count data reported to WHO headquarters.

WHO COVID-19 Dashboard is updated every Friday for the period of two weeks prior.

Counts primarily reflect laboratory-confirmed cases and deaths, based upon WHO case definitions; although some departures may exist due to local adaptations. Counts include both domestic and repatriated cases. Case detection, definitions, testing strategies, reporting practice, and lag times (e.g. time to case notification, and time to reporting of deaths) differ between countries, territories and areas. These factors, amongst others, influence the counts presented with variable under or overestimation of true case and death counts, and variable delays to reflecting these data at a global level.

All data represent date of reporting as opposed to date of symptom onset. All data are subject to continuous verification and may change based on retrospective updates to accurately reflect trends, changes in country case definitions and/or reporting practices. Significant data errors detected or reported to WHO may be corrected at more frequent intervals.

**New case and death counts from the Region of the Americas**
Starting from the week commencing on 11 September 2023, the source of the data from the Region of the Americas was switched to the aggregated national surveillances, received through the COVID-19, Influenza, RSV and Other Respiratory Viruses program in the Americas. Data have been included retrospectively since 31 July 2023.

**Rates**
<0.001 per 100,000 population may be rounded to 0.

Producer: World Health Organization  
Published: 2026  
Retrieved on: 2026-12-03  
Retrieved from: https://covid19.who.int/  
Direct download: https://srhdpeuwpubsa.blob.core.windows.net/whdh/COVID/WHO-COVID-19-global-daily-data.csv  
License: CC BY 4.0 (https://data.who.int/dashboards/covid19/)  

Citation: WHO COVID-19 Dashboard. Geneva: World Health Organization, 2020. Available online: https://covid19.who.int/

### Various sources – Population

Our World in Data builds and maintains a long-run dataset on population by country, region, and for the world, based on various sources.

You can find more information on these sources and how our time series is constructed on this page: https://ourworldindata.org/population-sources

Producer: Various sources  
Published: 2024-07-15  
Retrieved on: 2026-10-22  
Retrieved from: https://ourworldindata.org/population-sources  
License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)  

Citation: The long-run data on population is based on various sources, described on this page: https://ourworldindata.org/population-sources

    