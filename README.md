# Rexora — Power BI Retail Sales & Profit Analytics

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-2176D5?logo=powerbi&logoColor=white)](https://powerbi.microsoft.com/desktop/)
[![PBIP](https://img.shields.io/badge/Format-PBIP%20Project-F2C811?logo=powerbi&logoColor=black)](https://learn.microsoft.com/en-us/power-bi/developer/projects/projects-overview)
[![Pages](https://img.shields.io/badge/Pages-12-10B981)](#report-pages)
[![Visuals](https://img.shields.io/badge/Visuals-84-0EA5E9)](#report-pages)
[![Tables](https://img.shields.io/badge/Tables-10-6366F1)](#semantic-model)
[![Rows](https://img.shields.io/badge/Fact%20rows-9,993-F59E0B)](#data-sources)

**Rexora** is a complete, self-contained Power BI report analysing a retail
superstore business — sales, profit, discounting, geography, shipping
performance and loss risk — built as a **Power BI Project (`.pbip`)** so the
entire report is plain, diff-able text.

![Rexora — Geography report page](docs/screenshot-2026-12-08-135238.png)

*Above: the **Geography** page — profit by state (filled map), the 10
lowest-profit states, profit by region & category, and top 10 states by sales.*

---

## Table of contents

- [What's in this repo](#whats-in-this-repo)
- [Requirements](#requirements)
- [How to open the report](#how-to-open-the-report)
- [Report pages](#report-pages)
- [Semantic model](#semantic-model)
- [Measures](#measures)
- [Relationships](#relationships)
- [Data sources](#data-sources)
- [Report theme & design system](#report-theme--design-system)
- [Repository structure](#repository-structure)
- [Project metadata](#project-metadata)

---

## What's in this repo

| Item | Value |
|---|---|
| Report format | Power BI Project (PBIP) — file-based, source-controlled |
| Report definition schema | `report/3.4.0`, visual `2.15.0`, page `2.3.1` |
| Pages | 12 |
| Visuals | 84 |
| Semantic model tables | 10 (6 dimension/fact + 4 analysis) |
| DAX measures | 27 |
| Relationships | 6 (5 active, 1 inactive) |
| Source rows | 9,993 fact rows across 10 CSV files |
| Custom theme | `RexoraTheme.json` |
| Report background | `page_background.png` |

Everything needed to open the report is committed — there are **no external
data connections**. The semantic model reads from flat CSV files bundled in
`data/`, and a pre-processed `cache.abf` is included so Power BI can render
immediately without re-processing.

---

## Requirements

- **Power BI Desktop** — February 2025 release (2.145) or later is
  recommended; the project was authored against report definition
  `3.4.0` / visual `2.15.0`.
- Windows 10/11 (Power BI Desktop is a Windows application).
- No database, no gateway, no service account and no API keys are required.

> **Note on versioning:** PBIP files are forward-compatible, not
> backward-compatible. Opening in an older Desktop build may prompt you to
> upgrade the project.

---

## How to open the report

1. Clone the repository:

   ```powershell
   git clone https://github.com/sivayogancharan612-oss/Rexora-PowerBI.git
   cd Rexora-PowerBI
   ```

2. Open **Power BI Desktop**.
3. `File ▸ Open ▸ Project` and select **`Rexora.pbip`** in the repo root.
4. Wait for the model to load — the report opens directly onto the last
   active page.

To open it from a terminal instead:

```powershell
start Rexora.pbip
```

### Editing the report as source

Because PBIP is text-based, you can diff and review changes normally:

```powershell
git diff --stat
```

Each page lives in its own folder, and each visual is a separate
`visual.json`, so changes are granular and mergeable.

---

## Report pages

The report runs top-to-bottom as a narrative: land on the overview, drill
into each business dimension, then explore the OLAP operations.

| # | Page | Folder | Visuals | Focus |
|---|---|---|---:|---|
| 1 | **Overview** | `overview` | 14 | Landing page — KPI cards, sales & profit trend, category mix, top-line summary |
| 2 | **Products** | `products` | 7 | Product/sub-category performance, sales vs profit combo, pivot detail |
| 3 | **Geography** | `geography` | 8 | Profit by state map, lowest-profit states, profit by region & category, top states by sales |
| 4 | **Discount & Customers** | `discount` | 8 | Discount band analysis, customer-level sales & profit, trend lines |
| 5 | **Shipping** | `shipping` | 7 | Ship mode performance, shipping days trend, sales/profit by mode |
| 6 | **Loss Risk** | `lossrisk` | 10 | Loss rate KPIs, loss by category and discount band, at-risk segments |
| 7 | **State Detail** | `statedetail` | 9 | Per-state drill-down with KPI cards, trend and ranked bars |
| 8 | **OLAP 1 · Drill-down** | `olap1` | 5 | Moving from summary to detail — Year → Quarter → Month pivot |
| 9 | **OLAP 2 · Roll-up** | `olap2` | 5 | Moving up the hierarchy — City → State → Region pivot |
| 10 | **OLAP 3 · Slice** | `olap3` | 4 | Fixing one dimension — Category = Furniture, profit by sub-category |
| 11 | **OLAP 4 · Dice** | `olap4` | 3 | Filtering several dimensions at once — Region, Year, Segment |
| 12 | **OLAP 5 · Pivot** | `olap5` | 4 | Rotating the axis — re-orienting the same measures across dimensions |

Visual types used across the report: table/matrix (`tableEx`, `pivotTable`),
cards (`cardVisual`), bar/column/column-clustered, line, combo
(`lineClusteredColumnComboChart`), area, filled map, slicers and textboxes.

---

## Semantic model

A classic **star schema** with one fact table and five conformed dimensions,
plus four purpose-built analysis tables.

### Tables

| Table | Type | Columns | Measures | Purpose |
|---|---|---:|---:|---|
| `Fact_Sales` | Fact | 19 | 24 | Order-line grain: sales, profit, quantity, discount, dates, keys |
| `Dim_Date` | Dimension | 10 | — | Date hierarchy (Year / Quarter / Month / Weekday) |
| `Dim_Customer` | Dimension | 7 | — | Customer key, name, segment |
| `Dim_Product` | Dimension | 5 | — | Product key, category, sub-category |
| `Dim_Geography` | Dimension | 6 | — | Geography key, city, state, region |
| `Dim_ShipMode` | Dimension | 2 | — | Ship mode key and label (4 rows) |
| `Model_Metrics` | Analysis | 7 | — | Model-level summary metrics |
| `Feature_Importance` | Analysis | 2 | 1 | Driver ranking for profit/sales |
| `Loss_By_Category` | Analysis | 6 | 1 | Loss rate rolled up by category |
| `Loss_By_Discount_Band` | Analysis | 6 | 1 | Loss rate by discount band |

---

## Measures

All 27 DAX measures, by owning table.

### `Fact_Sales` — core business measures

| Measure | What it answers |
|---|---|
| `Total Sales` | Revenue across all order lines |
| `Total Profit` | Profit/loss across all order lines |
| `Total Quantity` | Units sold |
| `Average Discount` | Mean discount applied |
| `Profit Margin` | Profit as a share of sales |
| `Order Count` | Distinct number of orders |
| `Order Lines` | Total order lines (denominator for rates) |
| `Average Shipping Days` | Mean days from order to ship |
| `Customer Count` | Distinct customers |
| `Avg Order Value` | Sales per order |
| `Avg Profit per Line` | Profit per order line |
| `Line Share` | A line's share of the total |

### `Fact_Sales` — loss & risk measures

| Measure | What it answers |
|---|---|
| `Loss Lines` | Order lines that lost money |
| `Loss Rate` | Share of lines that lost money |
| `Total Loss` | Sum of losses only (excludes gains) |
| `Profit Gain` | Positive profit only — drives green series |
| `Profit Loss` | Negative profit only — drives red series |

### `Fact_Sales` — time intelligence

| Measure | What it answers |
|---|---|
| `Sales PY` / `Profit PY` | Prior-year sales and profit |
| `Sales YoY %` / `Profit YoY %` | Year-over-year growth |
| `Sales 2017 vs 2016 %` | Fixed two-year comparison |
| `Profit 2017 vs 2016 %` | Fixed two-year profit comparison |
| `Sales Previous Year (2016)` | Baseline year sales |

### Analysis tables

| Table | Measure | Purpose |
|---|---|---|
| `Feature_Importance` | `Feature Importance` | Normalised driver ranking |
| `Loss_By_Category` | `Category Loss Rate` | Loss rate per category |
| `Loss_By_Discount_Band` | `Band Loss Rate` | Loss rate per discount band |

---

## Relationships

```
Dim_Customer ──< Fact_Sales >── Dim_Product
                  │
                  ├── Dim_Geography
                  ├── Dim_ShipMode
                  └── Dim_Date   (Order Date Key)   ← active
                      Dim_Date   (Ship Date Key)   ← inactive (role-playing)
```

| Relationship | From | To | Active |
|---|---|---|:--:|
| `Fact_Sales_Customer Key_Dim_Customer` | `Fact_Sales.'Customer Key'` | `Dim_Customer.'Customer Key'` | ✅ |
| `Fact_Sales_Product Key_Dim_Product` | `Fact_Sales.'Product Key'` | `Dim_Product.'Product Key'` | ✅ |
| `Fact_Sales_Geography Key_Dim_Geography` | `Fact_Sales.'Geography Key'` | `Dim_Geography.'Geography Key'` | ✅ |
| `Fact_Sales_ShipMode Key_Dim_ShipMode` | `Fact_Sales.'ShipMode Key'` | `Dim_ShipMode.'ShipMode Key'` | ✅ |
| `Fact_Sales_Order Date Key_Dim_Date` | `Fact_Sales.'Order Date Key'` | `Dim_Date.'Date Key'` | ✅ |
| `Fact_Sales_Ship Date Key_Dim_Date` | `Fact_Sales.'Ship Date Key'` | `Dim_Date.'Date Key'` | ⬜ |

`Dim_Date` is a **role-playing dimension**: order date drives the active
relationship, ship date is available as an inactive one for shipping-duration
analysis.

---

## Data sources

Ten CSV files in `data/`, imported into the model. No live connections.

| File | Rows | Bytes | Description |
|---|---:|---:|---|
| `Fact_Sales.csv` | 9,993 | 1,153,037 | Order-line fact table |
| `Dim_Product.csv` | 1,862 | 152,716 | Products |
| `Dim_Date.csv` | 1,464 | 88,286 | Calendar |
| `Dim_Customer.csv` | 793 | 50,415 | Customers |
| `Dim_Geography.csv` | 632 | 31,696 | City / state / region |
| `Model_Metrics.csv` | 3 | 414 | Model summary metrics |
| `Feature_Importance.csv` | 12 | 349 | Driver ranking |
| `Loss_By_Category.csv` | 3 | 205 | Category loss rates |
| `Loss_By_Discount_Band.csv` | 3 | 187 | Discount-band loss rates |
| `Dim_ShipMode.csv` | 4 | 85 | Ship modes |

---

## Report theme & design system

The report uses a **custom registered theme** — `RexoraTheme.json` — plus a
tiled page background image, both declared in `report.json` under the
`RegisteredResources` package.

### Colour palette

| Role | Hex | Usage |
|---|---|---|
| Lime accent | `#A3E635` | Primary brand accent, table accent, "good" highlights |
| Green | `#22C55E` | `good` — positive profit, gains |
| Red | `#EF4444` | `bad` — losses, negative profit |
| Amber | `#FACC15` | `neutral` — warnings |
| Orange | `#F97316` | Secondary series |
| Violet | `#A78BFA` | Tertiary series |
| Sky | `#38BDF8` | Quaternary series |
| Rose | `#FB7185` | Quinary series |
| Emerald | `#34D399` | Senary series |
| Ink | `#111111` | Foreground / titles |
| Muted | `#6B7280` | Labels, axis text, headers |
| Canvas | `#F2F6EF` | Report background |
| Card border | `#E7ECE3` | 12px rounded visual borders |

`dataColors` is declared in order, so series colours stay stable across
every visual in the report.

### Type scale

| Text class | Font | Size | Colour |
|---|---|---:|---|
| Title | Segoe UI Semibold | 13 | `#111111` |
| Callout | Segoe UI Semibold | 28 | `#111111` |
| Label | Segoe UI | 10 | `#6B7280` |

### Global visual defaults

- **Cards** — white background, `#E7ECE3` border, 12px radius, left-aligned
  bold 13pt titles, 30pt values, 11pt muted category labels.
- **Axes** — 10pt `#6B7280`; category axis gridlines hidden, value axis
  gridlines `#EEF1EC`.
- **Legends** — top position, 10pt `#374151`.
- **Slicers** — bold 10pt headers.
- **Textboxes** — transparent background and border.
- **Outspace pane** — collapsed by default for a clean canvas.

---

## Repository structure

```
Rexora-PowerBI/
├── Rexora.pbip                      # Project entry point — open this
├── README.md
├── docs/
│   └── screenshot-2026-12-08-135238.png
├── data/                            # 10 source CSVs (no live connections)
│   ├── Fact_Sales.csv
│   ├── Dim_Customer.csv
│   ├── Dim_Date.csv
│   ├── Dim_Geography.csv
│   ├── Dim_Product.csv
│   ├── Dim_ShipMode.csv
│   ├── Feature_Importance.csv
│   ├── Loss_By_Category.csv
│   ├── Loss_By_Discount_Band.csv
│   └── Model_Metrics.csv
├── Rexora.Report/                   # Report artifact
│   ├── definition.pbir              #   link to the semantic model
│   ├── report.json                  #   theme + resource package registration
│   ├── version.json
│   ├── definition/
│   │   ├── report.json
│   │   ├── version.json
│   │   └── pages/
│   │       ├── pages.json           #   page order + active page
│   │       ├── overview/
│   │       │   ├── page.json        #   canvas, size, background
│   │       │   └── visuals/<id>/visual.json   # one file per visual
│   │       ├── products/ …
│   │       ├── geography/ …
│   │       ├── discount/ …
│   │       ├── shipping/ …
│   │       ├── lossrisk/ …
│   │       ├── statedetail/ …
│   │       └── olap1 … olap5/ …
│   └── StaticResources/RegisteredResources/
│       ├── RexoraTheme.json         #   custom report theme
│       └── page_background.png      #   page background image
└── Rexora.SemanticModel/            # Semantic model artifact
    ├── definition.pbism
    ├── diagramLayout.json
    ├── .pbi/cache.abf               #   pre-processed model cache
    └── definition/
        ├── database.tmdl
        ├── model.tmdl               #   culture, query order, annotations
        ├── relationships.tmdl       #   the 6 relationships above
        └── tables/*.tmdl            #   10 tables — columns + measures
```

**TMDL** (*Tabular Model Definition Language*) is the text format used for the
model — every column, measure and relationship is human-readable and
reviewable in a diff.

---

## Project metadata

| Field | Value |
|---|---|
| Project version | `1.0` |
| Report definition schema | `https://developer.microsoft.com/json-schemas/fabric/item/report/definition/report/3.4.0/schema.json` |
| Pages metadata schema | `pagesMetadata/1.1.0` |
| Model culture | `en-US` |
| Data source version | `powerBI_V3` |
| Theme import version | report `3.4.0` / visual `2.15.0` / page `2.3.1` |
| Auto-recovery | enabled |
| Enhanced tooltips | disabled |
| Active page at save | `olap3` (OLAP 3 · Slice) |

---

## License

No license has been applied to this repository yet. All rights reserved by
default — add a `LICENSE` file if you intend to open the work up.
