# Zara Sales Dashboard

A Power BI dashboard for exploring Zara product sales, estimated revenue, product placement, and promotion performance. The report uses the accompanying product-level dataset to compare results across product types, sections, and merchandising attributes.

## Dashboard

The report contains three views:

- **Executive Overview** — headline metrics and comparisons by product position, promotion status, section, and top products by estimated revenue.
- **Product Performance** — estimated revenue by product type, price versus sales volume, product performance by section, and revenue drivers.
- **Promotion Performance** — key influencers of sales volume, product placement distribution, and seasonal product performance.

### Executive Overview

![Zara executive overview dashboard](Screenshots/Zara_Exec_Overview.png)

### Product Performance

![Zara product performance dashboard](Screenshots/Zara_Product_Performance.png)

### Promotion Performance

![Zara promotion performance dashboard](Screenshots/Zara_Promotion_Performance.png)

The supplied dashboard screenshots display these headline metrics: **250 total products**, **456K total sales volume**, **$38.10M estimated revenue**, and **$85.23 average product price**. Values are from the screenshots and may change if the report or source data is refreshed.

## Dataset

`Datasets/Zara_Sales_Analysis.csv` contains 252 product records. It is semicolon-delimited and includes product details, sales volume, price, merchandising placement, promotion and seasonal flags, and product section. The dataset includes product information such as name, description, SKU, product URL, and scrape timestamp.

The CSV columns are:

| Column | Description |
| --- | --- |
| `Product ID` | Product identifier |
| `Product Position` | Store placement: Aisle, End-cap, or Front of Store |
| `Promotion` | Whether the product is marked as promoted |
| `Product Category` | Product category |
| `Seasonal` | Whether the product is marked as seasonal |
| `Sales Volume` | Recorded sales volume |
| `brand` | Brand name |
| `url` | Product page URL |
| `sku` | Stock keeping unit |
| `name` | Product name |
| `description` | Product description |
| `price` | Product price |
| `currency` | Price currency |
| `scraped_at` | Data collection timestamp |
| `terms` | Product type, such as jackets or shoes |
| `section` | Department section, such as MAN or WOMAN |

The report's **Total Product** card shows 250, while the CSV contains 252 rows. The dashboard metric and raw row count are reported as shown; they may use different counting logic.

## Open the report

1. Open `Dashboard/Zara Dashboard.pbix` in Microsoft Power BI Desktop.
2. If Power BI prompts for the source file, select `Datasets/Zara_Sales_Analysis.csv`.
3. Refresh the data to load the latest version of the CSV.

## Project files

```text
Dashboard/
  Zara Dashboard.pbix
Datasets/
  Zara_Sales_Analysis.csv
Screenshots/
  Zara_Exec_Overview.png
  Zara_Product_Performance.png
  Zara_Promotion_Performance.png
```