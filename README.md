# 🇳🇬 Financial Inclusion in Nigeria: EFInA Access to Financial Services (A2F) 2026 Dashboard

![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Weighted%20measures-288461)
![Power Query](https://img.shields.io/badge/Power%20Query-M-1B5E45)
![Survey](https://img.shields.io/badge/Survey-EFInA%20A2F%202026-0B6E4F)
![Respondents](https://img.shields.io/badge/Respondents-24%2C916-blue)
![Pages](https://img.shields.io/badge/Report%20pages-6-informational)
![Status](https://img.shields.io/badge/Status-In%20progress-yellow)

> **A six-page Power BI dashboard that turns the EFInA Access to Financial Services in Nigeria (A2F) 2026 survey into a weighted, population-level view of financial inclusion, geography, demographics, income and household conditions, and financial health. It covers 24,916 Nigerian adults, who represent about 119.3 million people once the survey weights are applied.**

![EFInA A2F 2026 Dashboard overview](screenshots/01_overview.png)

---

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [Business Problem and Objectives](#business-problem-and-objectives)
3. [Key Questions Answered](#key-questions-answered)
4. [Dataset Overview](#dataset-overview)
5. [Data Preparation and Quality](#data-preparation-and-quality)
6. [Data Model and Measures](#data-model-and-measures)
7. [Page-by-Page Walkthrough](#page-by-page-walkthrough)
8. [Headline Findings](#headline-findings)
9. [KPI and Metric Definitions](#kpi-and-metric-definitions)
10. [Limitations and Caveats](#limitations-and-caveats)
11. [Design Decisions](#design-decisions)
12. [Roadmap](#roadmap)
13. [Repository Structure](#repository-structure)
14. [How to Use This Project](#how-to-use-this-project)
15. [Tools and Skills Demonstrated](#tools-and-skills-demonstrated)
16. [About the Author](#about-the-author)
17. [Acknowledgements and Disclaimer](#acknowledgements-and-disclaimer)

---

## Executive Summary

Counting how many adults hold a bank account only tells part of the story of financial inclusion. This dashboard looks at **who is banked, who relies on other formal or informal services, who is excluded, and how financially healthy people are**, and lets the reader cut every number by region, zone, state, sector, gender and age group.

Every percentage is **weighted** with the survey's weighting variable, so the figures describe Nigerian adults, not only the people interviewed.

| Metric | Value | What it means |
| --- | --- | --- |
| **Respondents** | **24,916** | Consenting adults interviewed |
| **Adults represented (weighted)** | **about 119.3 million** | Sum of the survey weights |
| **Financially included** | **78.7%** | Banked, other formal or informal |
| **Banked** | **56.9%** | The survey's official access strand |
| **Other formal** | **16.0%** | Formal services outside banks |
| **Informal only** | **5.9%** | Informal services and nothing formal |
| **Financially excluded** | **21.3%** | Uses no formal or informal service |
| **Average financial health score** | **63.5 out of 100** | Weighted average |
| **Healthy or Emerging** | **50.5%** | Top two financial health segments |
| **Vulnerable or Critical** | **13.2%** | Bottom two financial health segments |
| **Good or High financial capability** | **51.2%** | Top two capability categories |

> **Bottom line:** nearly four in five adults use some financial service, but formal use is concentrated in everyday banking. ATM or debit cards (48.5%) and savings accounts (41.6%) dominate product use, while pensions (8.4%) and fixed deposits (5.3%) are far lower. Financial health is middling: half of adults are Healthy or Emerging, about 36% are Fragile and 13% are Vulnerable or Critical.

---

## Business Problem and Objectives

**Business problem.** Account ownership figures can overstate progress. Policymakers, regulators, providers and development partners need to know who is still excluded, how the included are faring, and where interventions would matter most.

**Objectives**

- Establish a **weighted baseline** of financial inclusion across the access strands.
- Show **how inclusion and financial health differ** across states, zones, sectors, genders, ages, education and livelihoods.
- Separate **formal product use** (cards, savings, pensions, investments) from broader inclusion.
- Describe **income sources and household conditions** that sit behind financial behaviour.
- Build the model so more survey sections can be added without redesigning it.

---

## Key Questions Answered

| # | Question | Page |
| --- | --- | --- |
| 1 | How included are Nigerian adults, and how healthy are their finances? | Overview |
| 2 | Which states and areas have the highest and lowest banked shares? | Geography |
| 3 | Who are the adults in the survey (age, education, livelihood, household role)? | Demographics |
| 4 | Where does income come from, and how do households live? | Income & Household |
| 5 | Which access strands and formal products do people use? | Financial Inclusion |
| 6 | How do financial health and capability vary across groups? | Financial Health |

---

## Dataset Overview

| Attribute | Detail |
| --- | --- |
| **Source** | EFInA Access to Financial Services in Nigeria (A2F) 2026 survey |
| **Grain** | One row per survey respondent in the core tables; long tables for multi-select questions |
| **Interviews** | 24,976 completed; 60 declined consent and were removed |
| **Analysed** | 24,916 adults |
| **Weights** | Survey weighting variable, summing to 119,261,668 adults |
| **Coverage** | 36 states plus the FCT, split by sector (rural and urban, as supplied) |
| **Gender** | 13,357 female, 11,424 male, 135 not recorded (after correction) |
| **Original width** | 2,183 variables; only the questions needed for the dashboard are modelled |

> **The data is not included in this repository.** It is distributed by EFInA under a data user licence. See [How to Use This Project](#how-to-use-this-project).

---

## Data Preparation and Quality

The model was built on a cleaned workbook that I audited against the original SPSS file before using it. These are the problems I found and what I did about them.

| Issue found | Fix |
| --- | --- |
| No link between respondents and geography, so state, zone and sector could not filter anything | Merged the enumeration-area key into the respondent table and linked it to the geography dimension; added geo-political zone and north/south region |
| 450 respondents had the wrong gender (315 men written as *Namiji*, *Okunrin*, *Nwoke* or *Man*, plus 135 with no sex, all labelled Female) | Mapped eight spellings across four languages to Male and Female and kept the 135 as *Not recorded* |
| Household table held only 17,042 home owners, because it was built from a question only owners answer | Rebuilt it for all 24,916 respondents; kept the multi-select acquisition methods in a separate bridge table |
| Multi-select answers (income sources, products, acquisition methods) stored as repeated rows | Kept as long tables and counted each respondent once with distinct-respondent measures |
| Age codes 95 and 96 (refused or don't know) mixed in with real ages | Left as supplied; the average age excludes these 206 records, noted on the page |
| Don't know, refused and not applicable answers | Kept as readable labels and excluded from the relevant charts, with the exclusion footnoted |
| Identifying columns (names, phones, GPS, addresses, device IDs) in the staging sheet | Never loaded into the model; 31 identifying columns excluded from all dashboard data |
| A damaged CSV export of the survey | Used the original SPSS file as the master copy |

Other fieldwork quality flags (dates outside the survey window, negative interview durations, a few very large weights) were recorded and do not affect the measures shown.

---

## Data Model and Measures

A star schema built in Power Query and DAX.

```
dim_geography ──(1:*)── dim_respondent ──(1:1)── fact_respondent_survey
                              │                            │ (1:*)
                         (1:1)│                   ┌────────┼──────────────────┐
                              │          fact_income_source  fact_financial_product  fact_financial_behaviour
                        dim_household              │                  │                      │
                              │ (1:*)      dim_income_source   dim_financial_product      dim_behaviour
                   bridge_house_acquisition
```

| Table | Rows | Role |
| --- | --- | --- |
| `fact_respondent_survey` | 24,916 | Scores, indexes, weights |
| `fact_income_source` | 548,477 | One row per respondent and income source |
| `fact_financial_product` | 395,637 | One row per respondent and product asked |
| `fact_financial_behaviour` | 547,934 | One row per respondent and behaviour |
| `dim_respondent` | 24,916 | Demographics, access strand |
| `dim_geography` | 2,303 | Enumeration areas with state, LGA, zone, sector |
| `dim_household` | one row per respondent | Dwelling and household characteristics |
| `bridge_house_acquisition` | one row per household and method | Home acquisition methods (multi-select) |
| `dim_income_source`, `dim_financial_product`, `dim_behaviour` | 23, 35, 22 | Lookups |

About 30 DAX measures drive the pages. The three patterns that matter most:

```DAX
-- Weighted population
Weighted Adults = SUM ( fact_respondent_survey[weighting_variable] )

-- Weighted share of adults in a group
Banked % =
DIVIDE (
    CALCULATE ( [Weighted Adults], dim_respondent[financial_access_strand] = "Banked" ),
    [Weighted Adults]
)

-- Count each respondent once, however many products they hold
Weighted Product Users =
CALCULATE (
    [Weighted Adults],
    TREATAS (
        CALCULATETABLE ( VALUES ( fact_financial_product[respondent_id] ),
            fact_financial_product[product_response] = "Yes" ),
        fact_respondent_survey[respondent_id] )
)
```

Averages are weighted too: each respondent's value is multiplied by their weight, summed, and divided by the sum of weights.

---

## Page-by-Page Walkthrough

All pages share a header, page navigator and six synced slicers (Region, Zone, State, Sector, Age group, Gender) with a *Clear all slicers* button.

### 1. Overview

*How included are Nigerian adults, and how healthy are their finances?*

![Overview](screenshots/01_overview.png)

- **Cards:** respondents, weighted adults, banked %, average financial health score, vulnerable or critical %.
- **Visuals:** banked share by state (map), financial health segments, banked share by gender and sector.
- **Insight strip:** three sentences generated by DAX, so they change with the filters.

**Key reads:** 56.9% of adults are banked and 21.3% are excluded; 50.5% are Healthy or Emerging; Fragile is the largest single segment at 36.4%.

### 2. Geography

*Where is banking highest and lowest?*

![Geography](screenshots/02_geography.png)

- **Visuals:** map of banked share by state, ranked bar chart of states, and a state table with respondents and banked %.

**Key reads:** among the highest-banked states are Kogi (95.5%), Lagos (94.0%), Delta (92.0%), Abuja (91.5%) and Enugu (90.7%). Bauchi, for comparison, is at 26.1%. State samples are about 500 respondents each, so small groups should be read with care.

### 3. Demographics

*Who are the adults in the survey?*

![Demographics](screenshots/03_demographics.png)

- **Cards:** weighted adults, female %, rural %, average age (37.5), secondary or higher education (62.5%).
- **Visuals:** age group, education, livelihood, marital status, household head relationship, and banked % by age group and gender.

**Key reads:** 25–34 and 35–44 are the largest age groups (29.2% and 26.8%); business owners (35.1%) and farmers (32.8%) are the biggest livelihood groups; women's banked share is lower than men's in every age band.

### 4. Income & Household

*Where does income come from, and how do households live?*

![Income and Household](screenshots/04_income_household.png)

- **Cards:** own their home (66.4%), business income (38.3%), agricultural income (33.0%), salary and wages (26.1%), domestic transfers (14.5%).
- **Visuals:** income sources, income by group, house ownership, home acquisition (home owners only), and a household characteristic chart switched with a field parameter (dwelling type, cooking facility, water source and others).

**Key reads:** adults often have more than one income source, so shares add past 100%. Own savings (55.8%) and inheritance (47.0%) are the main routes to owning a home.

### 5. Financial Inclusion

*Which access strands and formal products do people use?*

![Financial Inclusion](screenshots/05_financial_inclusion.png)

- **Cards:** financially included (78.7%), banked (56.9%), other formal (16.0%), informal only (5.9%), excluded (21.3%).
- **Visuals:** formal product use, adults using formal products by provider type, and the access strand by sector, gender and age group.

**Key reads:** ATM or debit card (48.5%) and savings account (41.6%) lead product use, ahead of pensions (8.4%), fixed deposits (5.3%) and current accounts (4.3%). Banked share is lowest among 18–24-year-olds and peaks in middle age.

### 6. Financial Health

*How financially healthy are adults, and for whom?*

![Financial Health](screenshots/06_financial_health.png)

- **Cards:** average score (63.5), Healthy or Emerging (50.5%), Fragile (36.4%), Vulnerable or Critical (13.2%), Good or High capability (51.2%).
- **Visuals:** health segments by zone, financial capability categories, and average health score by age group, livelihood and education.

**Key reads:** scores rise with education (primary 60.6, secondary 63.5, tertiary 69.4) and are highest for the formally employed (69.4) against farmers (63.5). The score peaks at ages 35–44 (65.4) and is lowest among 18–24-year-olds (59.4).

---

## Headline Findings

1. **About 79% of adults are financially included, and 21% are excluded.** Banked (56.9%) and other formal (16.0%) together give roughly 73% formally included.
2. **Formal product use is narrow.** Debit cards and savings accounts account for most formal use; pensions, fixed deposits and current accounts are far lower.
3. **Financial health is middling.** The average score is 63.5 out of 100; half of adults are Healthy or Emerging and 13.2% are Vulnerable or Critical.
4. **Education and livelihood matter.** Average health scores range from 60.6 (primary education) to 69.4 (tertiary), and from 63.5 (farmers) to 69.4 (formally employed).
5. **Women are less likely to be banked than men.** The gap shows in every age band and within both area types.
6. **Banking peaks in middle age.** Banked share is lowest at 18–24 and highest between 35 and 54.
7. **Income comes from several places.** Business (38.3%) and agriculture (33.0%) are the most common income groups, and 66.4% of adults own their home.
8. **Geography matters.** Banked share ranges from the 90s in Kogi, Lagos, Delta, Abuja and Enugu to the 20s in states such as Bauchi.

---

## KPI and Metric Definitions

| Metric | Definition |
| --- | --- |
| **Respondents** | Count of consenting adults interviewed (unweighted) |
| **Weighted Adults** | Sum of survey weights: the number of adults represented |
| **Share of Adults** | Weighted adults in a category ÷ weighted adults in the chart's selection |
| **Banked / Other formal / Informal only / Excluded %** | Weighted share of adults in each of the survey's official access strands |
| **Financially included %** | Banked + other formal + informal only |
| **Avg Financial Health Score** | Weighted average of each respondent's score as a percentage (total score ÷ 45) |
| **Healthy or Emerging %** | Weighted share in the *Healthy* and *Emerging Health* segments |
| **Fragile %** | Weighted share in the *Fragile* segment |
| **Vulnerable or Critical %** | Weighted share in the *Vulnerable* and *Critical* segments |
| **Good or High capability %** | Weighted share in the *Good* and *High* financial capability categories |
| **% Adults Using Product** | Weighted adults with at least one "Yes" in the selected products ÷ all weighted adults |
| **Own Home %** | Weighted share of adults living in a home they own |
| **Average Age** | Weighted average age, excluding 206 records coded 95 or 96 |

---

## Limitations and Caveats

- **Weighted, not raw.** The weights change the answers. For example, the share using a banking product is 50.6% unweighted and 55.9% weighted; the average health score is 62.5 unweighted and 63.5 weighted. Results here use the weighted figures.
- **Point estimates only.** The dashboard does not yet show confidence intervals or significance tests. Treat small groups (individual states and LGAs, with about 500 respondents per state) with caution.
- **Area labels are as supplied.** Some rural and urban labels look questionable (for example, Lagos is recorded as almost entirely rural). I have kept the labels as supplied and footnoted them rather than presenting area comparisons as confirmed findings. Pages show "labels as supplied" where the area split is used.
- **Product use is formal products only.** Mobile money and informal providers are captured in the access strand, not in the product charts.
- **Skip logic.** Some product questions were asked of fewer people, so shares of all adults can understate use among those asked.
- **Multi-select questions.** Income sources and home acquisition methods allow more than one answer, so shares add past 100%.
- **Weights are not trimmed.** A few respondents have very large weights. A sensitivity check is a sensible next step.
- **Coverage.** Six report pages are built; other survey sections are on the roadmap.

---

## Design Decisions

- **Palette from the EFInA logo:** green `#288461` as the main colour, with gold `#E1B562`, crimson `#A93E49`, orange `#BF794B` and light green `#749550` as accents. Financial health segments run crimson → green (Critical → Healthy).
- **Wireframe first:** pages were planned as wireframes at 1280 × 720 and then built to match.
- **Sorted bars for comparison;** donuts only for part-of-whole views with few slices.
- **Synced slicers and a *Clear all slicers* button** on every page.
- **Dynamic insight text:** DAX measures generate the sentences, so they follow the filters instead of going stale.
- **Field parameter** lets one household chart switch between characteristics.
- **Footnotes on every page** state the base, the weighting and what has been excluded.

---

## Roadmap

- Add the remaining survey sections: digital access, digital financial services, usage of providers, quality, awareness, financial needs, challenges and untapped potential.
- Add a **landing page** with section buttons and a back-to-contents button.
- Add confidence intervals and sample sizes in a **tooltip page**.
- Add a **state profile** page reached by drill-through.
- Add a compare-by selector (gender, area, region, age, education) that re-cuts every chart.

---

## Repository Structure

```
📦 efina-a2f-2026-dashboard
 ┣ 📂 dashboard
 ┃ ┗ 📄 EFInA_A2F_2026_Dashboard.pdf
 ┣ 📂 screenshots
 ┃ ┣ 🖼 01_overview.png
 ┃ ┣ 🖼 02_geography.png
 ┃ ┣ 🖼 03_demographics.png
 ┃ ┣ 🖼 04_income_household.png
 ┃ ┣ 🖼 05_financial_inclusion.png
 ┃ ┗ 🖼 06_financial_health.png
 ┣ 📂 dax
 ┃ ┗ 📄 measures.md
 ┗ 📄 README.md
```

The `.pbix` file is deliberately **not** included: it embeds the respondent-level survey data, which is licensed by EFInA.

---

## How to Use This Project

1. **Browse the dashboard** through the PDF in `dashboard/` and the images in `screenshots/`.
2. **Read the measures** in `dax/measures.md` to see how the weighted figures are calculated.
3. **To rebuild it yourself,** request the A2F 2026 dataset from EFInA under its data user licence, then:
   - clean and label the data (apply the fixes in [Data Preparation and Quality](#data-preparation-and-quality));
   - load the respondent, geography and household tables and the long tables for multi-select questions into Power BI;
   - create the relationships shown in [Data Model and Measures](#data-model-and-measures);
   - add the measures and build the six pages.

> Do not publish respondent-level data. Everything in this repository is aggregated.

---

## Tools and Skills Demonstrated

| Area | Detail |
| --- | --- |
| **BI and visualisation** | Power BI Desktop, page navigation, synced slicers, field parameters, conditional formatting, filled maps, stacked and clustered charts, dynamic text |
| **Data modelling** | Star schema, bridge table for multi-select answers, long fact tables, 1:1 and 1:many relationships |
| **DAX** | Weighted shares and averages, distinct-respondent counts with `TREATAS`, `KEEPFILTERS`, `REMOVEFILTERS`, parameter-driven measures |
| **Power Query (M)** | Merges, unpivoting, conditional columns, data typing, referenced queries |
| **Survey analysis** | Weighting, skip logic, multi-select handling, data validation against the source |
| **Data quality and privacy** | Source reconciliation, correcting inherited defects, removing identifying fields |
| **Communication** | Wireframing, documenting limitations, preparing a presentation brief and Q&A |

---

## About the Author

**[Ayomide Adewoye]**
[BSc Statistics, data analyst, and someone who checks the numbers twice before building the chart.]

[![linkedin.com/in/ayomide-adewoye-03b736323](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/your-handle)
[![github.com/adewoyeayomide1-oss](https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github)](https://github.com/your-handle)

---

## Acknowledgements and Disclaimer

Data comes from the **EFInA Access to Financial Services in Nigeria (A2F) 2026** survey. This is an independent analytical portfolio project. It is **not** an official EFInA publication and has not been endorsed by EFInA. All figures are my own calculations from the survey data.

⭐ *If you found this project useful, please consider starring the repository.*
