# DAX Measures: EFInA A2F 2026 Dashboard

This file documents the 29 measures behind the dashboard. All of them live in one table named `measure`, and column names follow the data model described in the main [README](../README.md#data-model-and-measures).

**Contents**

1. [Conventions](#conventions)
2. [Core measures](#core-measures)
3. [Access strand](#access-strand)
4. [Financial health](#financial-health)
5. [Demographics](#demographics)
6. [Products and income](#products-and-income)
7. [Household](#household)
8. [Insight text](#insight-text)
9. [Supporting columns and parameters](#supporting-columns-and-parameters)
10. [Validation values](#validation-values)

---

## Conventions

- **Everything is weighted.** The weight is `fact_respondent_survey[weighting_variable]`. A percentage is weighted adults in a group divided by weighted adults in the base, and an average multiplies each value by its weight first.
- **Formats.** Percentages use *Percentage, 1 decimal*. `Respondents` and `Weighted Adults` use *Whole number* with a thousands separator, and cards show `Weighted Adults` in millions through display units. `Average Age` and `Avg Financial Health Score` use one decimal. The `Insight` measures return text.
- **Counting a respondent once.** For questions where a person can answer "Yes" to several options (products, income sources), the measures collect distinct respondent IDs with `TREATAS` and then sum their weights once.
- **Relationships.** `dim_respondent` is one-to-one with `fact_respondent_survey`; the long tables filter from `fact_respondent_survey`. See the README for the full model.

---

## Core measures

### Respondents
Unweighted count of respondents, used for sample sizes.
```DAX
Respondents = COUNTROWS ( fact_respondent_survey )
```

### Weighted Adults
Number of adults represented, using the survey weight.
```DAX
Weighted Adults = SUM ( fact_respondent_survey[weighting_variable] )
```

### Share of Adults
Weighted share of the adults currently selected in a chart. Used for charts whose bars should add to 100%.
```DAX
Share of Adults =
DIVIDE (
    [Weighted Adults],
    CALCULATE ( [Weighted Adults], ALLSELECTED () )
)
```

---

## Access strand

The survey's official access strand (`dim_respondent[financial_access_strand]`) takes four values: *Banked*, *Other Formal*, *Informal* and *Excluded*.

### Banked %
```DAX
Banked % =
DIVIDE (
    CALCULATE ( [Weighted Adults], dim_respondent[financial_access_strand] = "Banked" ),
    [Weighted Adults]
)
```

### Other Formal %
```DAX
Other Formal % =
DIVIDE (
    CALCULATE ( [Weighted Adults], dim_respondent[financial_access_strand] = "Other Formal" ),
    [Weighted Adults]
)
```

### Informal Only %
```DAX
Informal Only % =
DIVIDE (
    CALCULATE ( [Weighted Adults], dim_respondent[financial_access_strand] = "Informal" ),
    [Weighted Adults]
)
```

### Excluded %
```DAX
Excluded % =
DIVIDE (
    CALCULATE ( [Weighted Adults], dim_respondent[financial_access_strand] = "Excluded" ),
    [Weighted Adults]
)
```

### Formally Included %
Banked plus other formal.
```DAX
Formally Included % =
DIVIDE (
    CALCULATE ( [Weighted Adults],
        dim_respondent[financial_access_strand] IN { "Banked", "Other Formal" } ),
    [Weighted Adults]
)
```

### Financially Included %
Banked, other formal or informal: everyone except the excluded.
```DAX
Financially Included % =
DIVIDE (
    CALCULATE ( [Weighted Adults],
        dim_respondent[financial_access_strand] IN { "Banked", "Other Formal", "Informal" } ),
    [Weighted Adults]
)
```

### Strand Share
Share of each strand within the chart's category (for example within each sector or age group), so each stacked bar adds to 100%. It removes both the strand and its sort-order helper column from the denominator.
```DAX
Strand Share =
DIVIDE (
    [Weighted Adults],
    CALCULATE (
        [Weighted Adults],
        REMOVEFILTERS (
            dim_respondent[financial_access_strand],
            dim_respondent[strand_order] )
    )
)
```

---

## Financial health

The financial health score is the sum of four component scores. `financial_health_percent` is the total score divided by 45, multiplied by 100.

### Avg Financial Health Score
Weighted average of the 0–100 score.
```DAX
Avg Financial Health Score =
DIVIDE (
    SUMX (
        fact_respondent_survey,
        fact_respondent_survey[financial_health_percent]
            * fact_respondent_survey[weighting_variable] ),
    [Weighted Adults]
)
```

### Healthy or Emerging %
```DAX
Healthy or Emerging % =
DIVIDE (
    CALCULATE ( [Weighted Adults],
        fact_respondent_survey[fhi_cat_updated_segment] IN { "Healthy", "Emerging Health" } ),
    [Weighted Adults]
)
```

### Fragile %
```DAX
Fragile % =
DIVIDE (
    CALCULATE ( [Weighted Adults],
        fact_respondent_survey[fhi_cat_updated_segment] = "Fragile" ),
    [Weighted Adults]
)
```

### Vulnerable or Critical %
```DAX
Vulnerable or Critical % =
DIVIDE (
    CALCULATE ( [Weighted Adults],
        fact_respondent_survey[fhi_cat_updated_segment] IN { "Vulnerable", "Critical" } ),
    [Weighted Adults]
)
```

### Good or High Capability %
```DAX
Good or High Capability % =
DIVIDE (
    CALCULATE ( [Weighted Adults],
        fact_respondent_survey[finlit_category] IN { "Good", "High" } ),
    [Weighted Adults]
)
```

### Segment Share
Share of each health segment within the chart's category (for example within each zone), so each bar adds to 100%.
```DAX
Segment Share =
DIVIDE (
    [Weighted Adults],
    CALCULATE (
        [Weighted Adults],
        REMOVEFILTERS (
            fact_respondent_survey[fhi_cat_updated_segment],
            fact_respondent_survey[segment_order] )
    )
)
```

---

## Demographics

### Female %
Female share among adults whose sex is recorded (the "Not recorded" group is excluded from the base).
```DAX
Female % =
DIVIDE (
    CALCULATE ( [Weighted Adults], dim_respondent[Gender] = "Female" ),
    CALCULATE ( [Weighted Adults], dim_respondent[Gender] IN { "Female", "Male" } )
)
```

### Rural %
Share of adults in areas the survey labels rural. Labels are used as supplied by the survey owner.
```DAX
Rural % =
DIVIDE (
    CALCULATE ( [Weighted Adults], dim_geography[sector] = "Rural" ),
    CALCULATE ( [Weighted Adults], ALL ( dim_geography[sector] ) )
)
```

### Average Age
Weighted average age, excluding 206 records coded 95 or 96 (refused or don't know).
```DAX
Average Age =
VAR Valid =
    FILTER ( fact_respondent_survey, RELATED ( dim_respondent[respondent_age] ) < 95 )
RETURN
    DIVIDE (
        SUMX ( Valid,
            RELATED ( dim_respondent[respondent_age] )
                * fact_respondent_survey[weighting_variable] ),
        SUMX ( Valid, fact_respondent_survey[weighting_variable] )
    )
```

### Secondary or Higher %
```DAX
Secondary or Higher % =
DIVIDE (
    CALCULATE ( [Weighted Adults], dim_respondent[education_group] = "Secondary Education" )
        + CALCULATE ( [Weighted Adults], dim_respondent[education_group] = "Tertiary Education" ),
    [Weighted Adults]
)
```

---

## Products and income

### Weighted Product Users
Weighted adults with at least one "Yes" in the selected products. Each respondent counts once, however many products they hold.
```DAX
Weighted Product Users =
CALCULATE (
    [Weighted Adults],
    TREATAS (
        CALCULATETABLE (
            VALUES ( fact_financial_product[respondent_id] ),
            fact_financial_product[product_response] = "Yes" ),
        fact_respondent_survey[respondent_id] )
)
```

### % Adults Using Product
```DAX
% Adults Using Product = DIVIDE ( [Weighted Product Users], [Weighted Adults] )
```

### Adults With Income Source
Weighted adults with at least one "Yes" in the selected income sources (or income group).
```DAX
Adults With Income Source =
CALCULATE (
    [Weighted Adults],
    TREATAS (
        CALCULATETABLE (
            VALUES ( fact_income_source[respondent_id] ),
            fact_income_source[income_response] = "Yes" ),
        fact_respondent_survey[respondent_id] )
)
```

### % Adults With Income Source
```DAX
% Adults With Income Source =
DIVIDE ( [Adults With Income Source], [Weighted Adults] )
```
Income-group cards (business, agricultural, salary and wages, domestic transfers) use this measure with a visual-level filter on `dim_income_source[income_source_group]`.

---

## Household

### Own Home %
```DAX
Own Home % =
DIVIDE (
    CALCULATE ( [Weighted Adults], dim_household[house_ownership_status] = "Own The House" ),
    [Weighted Adults]
)
```

### Acquisition Share of Owners
Share of home owners who acquired their home by each method. The base is home owners, and methods can overlap, so shares add past 100%.
```DAX
Acquisition Share of Owners =
DIVIDE (
    [Weighted Adults],
    CALCULATE (
        [Weighted Adults],
        REMOVEFILTERS ( bridge_house_acquisition ),
        dim_household[house_ownership_status] = "Own The House" )
)
```

---

## Insight text

Sentences shown under the Overview charts. They are measures, so they update with the slicers.

### Insight 1
```DAX
Insight 1 =
"Access: " & FORMAT ( [Banked %], "0.0%" ) & " of adults are banked and "
    & FORMAT ( [Excluded %], "0.0%" ) & " are financially excluded."
```

### Insight 2
```DAX
Insight 2 =
"Financial health: " & FORMAT ( [Healthy or Emerging %], "0.0%" )
    & " are Healthy or Emerging; " & FORMAT ( [Vulnerable or Critical %], "0.0%" )
    & " are Vulnerable or Critical."
```

### Insight 3
Reports the banked share by area label without asserting a finding, because the rural and urban labels are as supplied by the survey owner.
```DAX
Insight 3 =
VAR Rural = CALCULATE ( [Banked %], dim_geography[sector] = "Rural" )
VAR Urban = CALCULATE ( [Banked %], dim_geography[sector] = "Urban" )
RETURN
    "Banked by area label: " & FORMAT ( Rural, "0.0%" ) & " rural, "
        & FORMAT ( Urban, "0.0%" ) & " urban (labels as supplied)."
```

---

## Supporting columns and parameters

| Item | Where | Purpose |
| --- | --- | --- |
| `strand_order` | `dim_respondent` | Sorts the access strand Banked, Other Formal, Informal, Excluded |
| `segment_order` | `fact_respondent_survey` | Sorts health segments Critical to Healthy |
| `finlit_order` | `fact_respondent_survey` | Sorts capability Low to High |
| `Household characteristic` | Field parameter | Lets one chart switch between dwelling type, floor material, cooking facility, water source and household members with a bank account |

Each helper column is set as the **Sort by column** of its label column and hidden from the report view.

---

## Validation values

With no filters or slicers applied, the measures should return:

| Measure | Expected |
| --- | --- |
| `Respondents` | 24,916 |
| `Weighted Adults` | about 119,261,668 (119.3M on cards) |
| `Banked %` | 56.9% |
| `Other Formal %` | 16.0% |
| `Informal Only %` | 5.9% |
| `Excluded %` | 21.3% |
| `Financially Included %` | 78.7% |
| `Avg Financial Health Score` | 63.5 |
| `Healthy or Emerging %` | 50.5% |
| `Fragile %` | 36.4% |
| `Vulnerable or Critical %` | 13.2% |
| `Good or High Capability %` | 51.2% |
| `Average Age` | 37.5 |
| `Secondary or Higher %` | 62.5% |
| `Own Home %` | 66.4% |

Segment shares should read Fragile 36.4%, Emerging Health 32.4%, Healthy 18.1%, Vulnerable 13.0% and Critical 0.2%, and the four access strands should add to 100%.
