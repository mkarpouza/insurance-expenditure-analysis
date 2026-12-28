# Insurance Expenditure Analysis (Greece 2008–2020)

Analysis of household insurance spending patterns in Greece across different years, insurance types, geographic areas, and household groups. The project focuses on identifying trends and differences in insurance expenditure using SQL and Python.

## Dataset

The dataset includes household insurance expenditure data in Greece for the years 2008, 2014, and 2020. Values are average monthly amounts per household in euros, not adjusted for inflation.

**Source:** Hellenic Statistical Authority (ELSTAT), Household Budget Survey 2008, 2014 and 2020.

It provides information on:
- Insurance type (Life, Home, Health, Motor & Travel)
- Geographic area (Urban / Rural)
- Household spending groups
- Region and occupation (used in SQL analysis)
- National totals for all households (used for the overall trends)

**Note:** The Attica and Peloponnese labels in ELSTAT's 2014 regional table appear to be reversed and were corrected here.

## Tools

- Excel for initial data preparation and dataset storage
- SQL for data exploration and aggregation
- Python (pandas, matplotlib) for data analysis and visualization

## Key Insights

**1. Overall trend**
- Average monthly insurance expenditure per household declined from €49.79 in 2008 to €34.94 in 2014 and €31.96 in 2020 (-36% overall), with a sharp drop from 2008 to 2014 and a more gradual decrease thereafter.

**2. Insurance types**
- **Health:** Decreased from 2008 to 2014 and then recovered, exceeding its 2008 level by 2020 (€7.66, €5.05, €8.51).
- **Home and Life:** Gradual decline from 2008 to 2020.
- **Motor & Travel:** Largest spending category across all years, with a significant decrease from 2008 to 2020.

**3. Urban vs Rural (2020)**
- Urban households spend more on insurance across all product types compared to rural households.
- The largest differences are observed in in Health (€9.97 vs €2.01) and Motor & Travel insurance (€21.33 vs €15.93).

**4. Health insurance spending (2020)**
- Health insurance expenditure increases strongly across higher household groups.
- Spending rises significantly above the €2,200 range, while remaining relatively low for lower groups.
- This suggests a strong positive relationship between household economic capacity and private health insurance spending.
