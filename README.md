<p align="center">
  <img src="docs/assets/banner.svg" alt="RetailTrendSense" width="100%">
</p>

<p align="center">
  <img alt="data: CSV" src="https://img.shields.io/badge/data-CSV-217346">
  <img alt="rows: 10,000" src="https://img.shields.io/badge/rows-10%2C000-C92A2A">
  <img alt="columns: 20" src="https://img.shields.io/badge/columns-20-1A1A1A">
</p>

<p align="center"><b>A dataset for demand forecasting practice</b><br>
<i>Daily retail records with price, stock, weather, holidays and competitor price next to units sold.</i></p>

<p align="center">
  <a href="seasonal_demand_dataset_10k.csv"><b>Open the data</b></a> |
  <a href="#columns"><b>Columns</b></a>
</p>

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## Columns

| Group | Columns |
|---|---|
| Product | `Product_ID`, `Category`, `Brand`, `Price`, `Cost`, `Competitor_Price` |
| Store | `Store_ID`, `Store_Location`, `Store_Size`, `Stock_Level` |
| Time | `Date`, `Month`, `Season`, `Holiday`, `Weekend` |
| Weather | `Temperature`, `Weather` |
| Sales | `Units_Sold`, `Discount_Percentage`, `Advertising_Spend` |

<p align="center"><img src="docs/assets/divider.svg" alt="" width="100%"></p>

## Quickstart

```bash
git clone https://github.com/patelhashilkumar/RetailTrendSense.git
cd RetailTrendSense

```

```python
import pandas as pd

df = pd.read_csv("seasonal_demand_dataset_10k.csv", parse_dates=["Date"])
print(df.groupby("Season")["Units_Sold"].mean())
```
