# Power BI Activity Dashboard — Portfolio

Interactive sales-activity dashboard built in Power BI, published as a portfolio piece.
All data has been **anonymized** (IDs remapped, company name removed) — the underlying
business logic, model and DAX are the original work.

> **Status:** portfolio / case study. The original Power BI file (`.pbix`) is not included
> because it comes from a confidential hiring case (AB InBev / Bees take-home test).
> The anonymized dataset below lets you rebuild or explore the model freely.

## What's in this repo

```
.
├── README.md
├── data/
│   ├── PBI_users.xlsx      # 8 sales reps / users
│   ├── PBI_orders.xlsx     # ~1,660 orders, Jan–Nov 2024
│   ├── PBI_items.xlsx      # line items (beer, nab, soda, liquor)
│   └── PBI_targets.xlsx    # monthly targets by city/category
└── (# Power BI Activity Dashboard

Portfolio project built from anonymized sales activity data.

## Files

- `PBI_users.xlsx`
- `PBI_orders.xlsx`
- `PBI_targets.xlsx`
- `data/PBI_items.xlsx`

## Model and analysis

The dataset contains users, orders, targets, and product items. Validate table grain and key uniqueness before building relationships or comparing actuals with monthly targets.

Suggested report views include revenue and order count over time, performance by city and product category, and actuals compared with targets.

## Data quality notes

- `item_id` is repeated in the items table; check join cardinality to avoid inflating totals.
- City labels are inconsistent, and some city values are missing.
- Some items have no category.
- Target amounts vary widely; confirm the units before calculating attainment.

## Rebuild in Power BI Desktop

1. Download the four Excel workbooks.
2. Import each workbook with **Get data → Excel**.
3. Check types, nulls, keys, and table grain in Power Query.
4. Create and validate relationships, then add measures and report pages.

## Anonymization

Identifiers were remapped while the table structure was preserved. Real city names, dates, categories, revenue, and targets remain in the data.

## Author

**João Victor Oliveira** — Data Analyst
GitHub: https://github.com/jvoliveirafinancasdados

## License

The repository includes an MIT license. Check the source terms before reusing the underlying dataset.
optional) powerbi-activity-dashboard.pbix   # add your own build
```

## Data model (star schema)

```
users (dim) ──┐
              ├── orders (fact) ── items (dim/bridge)
targets (fact)┘
```

- **users** — sales reps, city, region
- **orders** — order header: date, user, city, status
- **items** — line items: product, category, quantity, revenue
- **targets** — monthly targets by city & category

## Key KPIs (DAX)

- Total revenue, orders, units
- Revenue vs. target (% attainment)
- Average ticket, items per order
- Top products / categories / reps
- Monthly trend and YoY growth
- City-level performance (São Paulo, Rio de Janeiro, Campinas)

## Data-governance findings (the "so what")

The dataset was intentionally kept **as-is** to showcase data-quality work:

1. **items.item_id is not unique** (~413 rows / ~231 distinct IDs) — a direct join inflates
   revenue by category. Fix: aggregate items before joining, or use a composite key.
2. **Inconsistent city naming** — "São Paulo" vs "SP", "Rio de Janeiro" vs "RJ", plus nulls.
   Fix: a standardization table or Power Query Text.Proper + replace.
3. **Null category** in ~1.2% of items — excluded from category KPIs or bucketed as "Other".
4. **Target scale inconsistency** (300 to 150,000) — normalize units before attainment %.

## How to use

1. Download the four .xlsx files from data/.
2. Open Power BI Desktop (free) → Get Data → Excel → load all four.
3. Build the star schema above and the DAX measures.
4. (Optional) Publish to your own Power BI workspace.

## Anonymization notes

- user_id, item_id/product_id, order_id remapped to sequential ranges.
- Company name and original identifiers removed.
- Revenue, dates, categories, cities and targets kept (they are the substance of the dashboard).
- City names kept real (São Paulo, Rio de Janeiro, Campinas) — generic, non-confidential.

## Author

**João Victor Oliveira** — Data Analyst (Power BI, SQL, Python)
- GitHub: https://github.com/jvoliveirafinancasdados
- LinkedIn: (add your profile URL)

## License

MIT — free to use, adapt and share. Attribution appreciated.
