# 🧱 dbt + Databricks Medallion Models for Power BI

A dbt project on **Databricks** that turns raw retail data into clean **bronze → silver → gold** models, ready for Power BI dashboards.

![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black)

## 🏗️ Data flow

```
Source tables ─► Bronze (raw copies) ─► Silver (cleaned, joined) ─► Gold (business KPIs) ─► Power BI
```

| Layer | Models |
|---|---|
| Bronze | sales, customer, product, store, date, returns |
| Silver | cleaned sales, customer info, product, store, date, returns |
| Gold | customer spend, sales by category, product returns, stores by country |

## ✨ Features

- Sources declared in `models/source/source.yml`
- Custom macros: `generate_schema` (layer-based schemas) and `multiply`
- Generic test `non_negative_test` for numeric columns
- Seeds (`raw_users.csv`, `lookup.csv`) and Jinja examples in `analyses/`

## 📁 Project structure

```
dbt_tutorial/
├── models/{source,bronze,silver,gold}/
├── macros/  seeds/  snapshots/  analyses/  tests/
└── dbt_project.yml
```

## 🚀 Run it

```bash
uv sync                       # or: pip install -r requirements.txt
cd dbt_tutorial
dbt debug                     # check the Databricks connection
dbt seed && dbt run && dbt test
```

Set your Databricks host, HTTP path and token in `~/.dbt/profiles.yml`. Never commit the token.
