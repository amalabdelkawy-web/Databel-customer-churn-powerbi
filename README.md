# Databel Customer Churn Analysis (Power BI)

<img width="932" height="645" alt="Screenshot 2026-12-23 193223" src="https://github.com/user-attachments/assets/df8b90f7-6424-4298-b3b3-9d999aff9650" />


## 1. Dataset: Databel - Data
- **File:** `Databel - Data.csv` (CSV, comma-delimited, Windows-1252)
- **Size:** 6,687 customers, 29 columns, one row per customer, no duplicate IDs
- **Geography:** 51 state codes (US)

| Group | Columns |
|---|---|
| Customer | Customer ID, Phone Number, State, Gender, Age, Under 30, Senior |
| Account | Account Length (in months), Contract Type, Payment Method, Group, Number of Customers in Group |
| Usage | Local Calls, Local Mins, Intl Calls, Intl Mins, Intl Active, Avg Monthly GB Download, Customer Service Calls |
| Plans and charges | Intl Plan, Unlimited Data Plan, Device Protection & Online Backup, Extra Data Charges, Extra International Charges, Monthly Charge, Total Charges |
| Churn | Churn Label, Churn Category, Churn Reason |

## 2. Objective
Measure customer churn, find which customers leave and why, and support retention decisions.

## 3. Data cleaning (Power Query)
| Step | Action |
|---|---|
| Source | Import the CSV (29 columns) |
| Promoted Headers | Use the first row as column names |
| Changed Type | Assign text, whole number and decimal types |

`Churn Category` and `Churn Reason` are empty for 4,918 rows. This is expected: 4,891 are retained customers, and the other 27 are churned customers with no recorded reason.

```powerquery
let
    Source = Csv.Document(File.Contents("path\to\Databel - Data.csv"),
        [Delimiter=",", Columns=29, Encoding=1252, QuoteStyle=QuoteStyle.None]),
    #"Promoted Headers" = Table.PromoteHeaders(Source, [PromoteAllScalars=true]),
    #"Changed Type" = Table.TransformColumnTypes(#"Promoted Headers",{
        {"Customer ID", type text}, {"Churn Label", type text},
        {"Account Length (in months)", Int64.Type}, {"Local Calls", Int64.Type},
        {"Local Mins", type number}, {"Intl Calls", Int64.Type}, {"Intl Mins", type number},
        {"Intl Active", type text}, {"Intl Plan", type text},
        {"Extra International Charges", Int64.Type}, {"Customer Service Calls", Int64.Type},
        {"Avg Monthly GB Download", Int64.Type}, {"Unlimited Data Plan", type text},
        {"Extra Data Charges", Int64.Type}, {"State", type text}, {"Phone Number", type text},
        {"Gender", type text}, {"Age", Int64.Type}, {"Under 30", type text}, {"Senior", type text},
        {"Group", type text}, {"Number of Customers in Group", Int64.Type},
        {"Device Protection & Online Backup", type text}, {"Contract Type", type text},
        {"Payment Method", type text}, {"Monthly Charge", Int64.Type}, {"Total Charges", Int64.Type},
        {"Churn Category", type text}, {"Churn Reason", type text}})
in
    #"Changed Type"
```

## 4. Data modelling (DAX)
The model is one flat fact table, `Databel - Data`, plus a `measure` table that holds the calculations. No relationships are needed.

### Calculated columns
```dax
churn = IF('Databel - Data'[Churn Label] = "yes", 1, 0)

Age (bins) =
IF(
    ISBLANK('Databel - Data'[Age]),
    BLANK(),
    INT('Databel - Data'[Age] / 5) * 5
)
```

### Measures
```dax
Total Customer = COUNTA('Databel - Data'[Customer ID])
Churned customer = SUM('Databel - Data'[churn])
Retained customer = [Total Customer] - [Churned customer]
Churn rate = [Churned customer] / [Total Customer]
Total charge = SUM('Databel - Data'[Total Charges])
Average monthly charge = AVERAGE('Databel - Data'[Monthly Charge])
```

## 5. Dashboard build
One page (2450 × 1700) with a custom maroon theme.

| Visual | Fields | Purpose |
|---|---|---|
| 4 list slicers | Contract Type, Gender, State, Group | Filter the page |
| Card | 6 measures | Headline KPIs |
| Line chart | Customer Service Calls, Churn rate | Effect of support calls |
| Donut chart | Churn Category, Churned customer | Main churn categories |
| Map | State; size = Churn rate; tooltips = customer counts | Geographic view |
| Bar chart | Churn Reason, Churned customer | Top reasons |
| Line and column chart | Age (bins), Total Customer, Churn rate | Churn by age |

## 6. Key results
| KPI | Value |
|---|---|
| Total customers | 6,687 |
| Churned / retained | 1,796 / 4,891 |
| Churn rate | 26.9% |
| Average monthly charge | $31.03 |
| Total charges | $7.25M |

## 7. Insights
- **Contract:** month-to-month churn is 46.3%, against 11.3% for one year and 2.8% for two years.
- **Support calls:** churn rises from 8.9% (no calls) to 87.5% (3 calls) and about 100% (4 to 5 calls).
- **Competitors:** they account for 44.8% of churn, led by better offers (303) and better devices (297).
- **Seniors:** 38.5% churn, against 24.2% for others.
- **Groups:** 6.5% churn in a group, against 32.9% outside one.
- **State:** California is highest at 63.2% (68 customers).

## 8. Recommendations
- Offer incentives to move month-to-month customers to longer contracts.
- Follow up with customers by their second service call.
- Review competitor offers and device options.
- Promote group plans, and investigate California.

## 9. Tools
Power BI Desktop, Power Query (M), DAX
