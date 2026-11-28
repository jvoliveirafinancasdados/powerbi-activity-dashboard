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
└── (optional) powerbi-activity-dashboard.pbix   # add your own build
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
