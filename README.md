# Airbnb NYC Market Intelligence | Power BI

An interactive **two-page Power BI market intelligence dashboard** exploring Airbnb listings across New York City's five boroughs. The report combines listing supply, pricing, neighbourhood patterns, host categories, review activity and calendar availability to support market comparisons.

## Dashboard pages

### Page 1 — Market Overview & Geographic Intelligence
- **KPI cards:** Total Listings, Total Hosts, Average Nightly Price, Median Nightly Price and Price Data Coverage
- **Top 10 Neighbourhoods by Airbnb Listings:** highest listing concentrations
- **Room Type Distribution:** accommodation mix
- **Airbnb Listings by Price Category:** Budget, Mid-Range, Premium and Luxury
- **NYC Borough Shape Map:** geographic distribution of listings
- Interactive borough, neighbourhood and room-type slicers
  <img width="864" height="637" alt="Airbnb Dashboard" src="https://github.com/user-attachments/assets/5f484588-333b-47e3-bc0d-efd661ea2493" />


### Page 2 — Airbnb Host, Reviews & Availability Analytics
- **KPI cards:** Total Reviews, Reviewed Listings, Availability Rate and Average Reviews per Listing
- **Monthly Review Trends:** review volume and month-on-month change
- **Host Price Comparison:** single-listing versus multi-listing hosts
- **Monthly Availability Rate:** variation in calendar availability
- **Neighbourhood Market Opportunity Matrix:** compares listing counts, average nightly price, total reviews, availability rate and price data coverage by borough
<img width="861" height="646" alt="Airbnb Dashboard Page 2" src="https://github.com/user-attachments/assets/5acbea14-420f-4b46-bfe9-bf1a51e5d0e6" />
## Key findings

| Metric | Value |
|---|---:|
| Total listings | 29,918 |
| Total hosts | ~16,000 |
| Average nightly price | $310.19 |
| Median nightly price | $182 |
| Price data coverage | 65% |
| Total reviews | 999,909 |
| Overall availability rate | 51.76% |

- **Manhattan:** highest number of listings (13,681) and highest average nightly price ($443.79).
- **Brooklyn:** highest total review activity (404,954).
- **Staten Island:** lowest average nightly price ($140.21) and highest availability rate (72.07%).
- **Room types:** entire homes/apartments account for 54.85% of listings and private rooms for 42.96%.

*Figures are from the project snapshot and respond to dashboard filters. Reviews measure review activity, and calendar availability measures available nights.*

## Datasets and preprocessing

Four publicly available NYC datasets from [Inside Airbnb](https://insideairbnb.com/get-the-data/) were integrated:

| Dataset | Table | Purpose |
|---|---|---|
| `listings.csv` | `dimlistings` | Listing, host, location, room type and price information |
| `neighbourhoods.csv` | `dimlocation` | Borough and neighbourhood lookup |
| `reviews.csv` | `factreviews` | Listing-level review dates |
| `calendar.csv.gz` | `factcalendar` | Listing-date availability |

Preprocessing included selecting relevant columns, cleaning text and missing values, removing invalid or duplicate IDs as appropriate, converting prices to numbers, standardizing dates and Boolean availability, and creating neighbourhood keys.

## Data model

The project follows a **fact constellation (galaxy) schema**, with `factreviews` and `factcalendar` as fact tables and `dimlistings`, `dimlocation` and `DimDate` as dimensions. One-to-many relationships enable cross-table analysis and interactive filtering.

## DAX highlights

The project includes measures for total listings, hosts, average/median prices, price data coverage, review trends, availability rates and neighbourhood ranking.

```dax
Neighbourhood Price Rank =
RANKX(
    FILTER(
        ALLSELECTED(dimlocation[neighbourhood]),
        NOT ISBLANK([Average Nightly Price])
    ),
    [Average Nightly Price],
    ,
    DESC,
    DENSE
)
```

The **Top 10 Neighbourhoods** chart on Page 1 uses a **Top N filter based on Total Listings**, not the price-rank measure.

## Open the Power BI project

1. Download or clone this repository once the project files have been uploaded.
2. Open `Airbnb_Project.pbip` using **Power BI Desktop**.
3. If prompted, configure source file paths and refresh from the original Inside Airbnb datasets.
4. Explore the two report pages with the interactive slicers.

## Tools

Power BI Desktop · Data Preprocessing · Dimensional Modelling · DAX · Interactive Dashboards · NYC Shape Map

## References

- [Inside Airbnb — Get the Data](https://insideairbnb.com/get-the-data/)
- [Microsoft Power BI documentation](https://learn.microsoft.com/power-bi/)
- [Microsoft DAX documentation](https://learn.microsoft.com/dax/)

Academic data analytics and visualization project.
