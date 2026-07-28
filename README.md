# Retail Customer, Basket and Category Analytics for a Grocery Business

End-to-end retail analytics case study using the **Instacart Online Grocery Shopping / Market Basket Analysis** dataset. The project focuses on customer behaviour, basket composition, category performance, data validation, and executive-level recommendations for a grocery retailer.

---

## 1. Business problem

**Core question**

> How can a grocery retailer improve repeat purchasing, category performance, and customer retention by understanding order behaviour, reorder patterns, and customer value segments?

In a competitive grocery market, retailers need to:

- Understand which customers are most valuable and most at risk.
- Identify which categories and products drive repeat purchases vs one-off baskets.
- Optimize assortment, promotions, and retention tactics based on observed order behaviour.

This case study uses real-world scale data from Instacart: a sample of **3M+ grocery orders from 200k+ users**, with detailed information on orders, products, aisles, departments, and reorder behaviour.

---

## 2. Dataset overview

This project uses the **Instacart Market Basket Analysis** dataset (Kaggle), which provides a relational set of anonymised tables describing customers' orders over time.

Key facts:

- ~3 million prior orders.
- >200,000 users with between 4 and 100 orders each.
- ~50,000 products organised into aisles and departments.
- Day-of-week and hour-of-day for every order, plus days since prior order.

**Core tables used in this project**:

- `orders` – all orders placed by users over time (eval_set, sequence number, DOW, hour, days since prior order).
- `order_products__prior` – line items for historical (prior) orders, including a `reordered` flag.
- `products` – product attributes and links to aisle and department.
- `aisles` – aisle IDs and names.
- `departments` – department IDs and names.

This structure naturally supports a **relational model**:

- One user → many orders.
- One order → many order lines.
- One product → belongs to one aisle and one department.

---

## 3. Project scope and modules

The project is intentionally constrained to four analysis modules to keep it solo-feasible and polished.

### 3.1 Customer behaviour

- Order frequency and order count per customer.
- Average and maximum days between orders.
- Reorder behaviour (how often customers repeat products).
- RFM-style customer value segments (e.g. high-value loyal, core repeat, mid potential, low engagement).

### 3.2 Basket and reorder analysis

- Basket size distribution and typical basket sizes.
- Basket-level reorder rates.
- Day-of-week and hour-of-day patterns in ordering.
- Relationship between basket size and reorder behaviour.

### 3.3 Category and product performance

- Top departments and aisles by volume.
- Bestselling products by order lines.
- High-volume vs high-reorder products (habitual vs one-off).
- Category timing patterns (e.g. weekend vs weekday demand).

### 3.4 Data quality and recommendations

- Row counts, key uniqueness, null checks, referential integrity across tables.
- Sanity checks on domains (e.g. DOW 0–6, hour 0–23, days since prior order).
- Translating findings into clear commercial actions for a grocery retailer.

---

## 4. Key business questions

The analysis is structured to answer 8–10 stakeholder-friendly questions:

1. Which customer groups are the most valuable by order frequency and repeat behaviour?
2. After how many days do customers usually reorder?
3. When do customers place the most orders (by day-of-week and hour-of-day)?
4. Which departments and aisles drive the highest activity?
5. Which products exhibit strong reorder behaviour and look like habitual purchases?
6. Which basket sizes are most common, and how does basket size relate to reorder behaviour?
7. Which customer segments are at risk of becoming inactive?
8. Which categories and products are best suited for retention campaigns vs assortment/price investigation?
9. How should a grocery retailer prioritise actions to grow repeat purchasing and category performance?

---

## 5. Deliverables

This repo is structured around five core deliverables.

1. **Relational data model**
   - ERD showing relationships between `orders`, `order_products__prior`, `products`, `aisles`, and `departments`.

2. **SQL query pack**
   - Schema creation and data loading scripts.
   - Data-quality checks (row counts, key uniqueness, nulls, referential integrity).
   - Customer, basket, timing, and category analysis queries.

3. **Analysis notebook (Python)**
   - Data validation, profiling, and descriptive statistics.
   - RFM-style segmentation and customer-level metrics.
   - Basket and category analytics for storytelling and charting.

4. **Executive dashboard**
   - 4 pages: Overview, Customers, Categories, Basket Insights.
   - Designed for a retail BI audience (e.g. Sainsbury's / FMCG analytics teams) using tools such as Power BI or Tableau.

5. **Insight summary / README for business stakeholders**
   - 5–7 key insights.
   - Concrete recommendations for retention, cross-sell, and category strategy.
   - Future extensions and limitations.

---

## 6. Repository structure

Planned repo layout:

```text
retail-customer-basket-analytics/
├── data/
│   ├── raw/          # Original Instacart CSVs (not committed)
│   └── processed/    # Cleaned / aggregated extracts
├── sql/
│   ├── 01_schema.sql
│   ├── 02_data_quality_checks.sql
│   ├── 03_customer_behaviour.sql
│   ├── 04_basket_reorder_analysis.sql
│   ├── 05_category_product_performance.sql
│   └── 06_dashboard_views.sql
├── notebooks/
│   └── instacart_retail_case_study.ipynb
├── dashboard/
│   └── dashboard-outline.md
├── docs/
│   ├── data-dictionary.md
│   ├── business-questions.md
│   ├── insight-deck-outline.md
│   └── project-plan.md
└── README.md
```

The raw Instacart CSVs are not checked into source control; only derived or downsampled data (if needed) lives under `data/processed/`.

---

## 7. Technical stack

- **Data storage / querying**: DuckDB / SQLite / PostgreSQL (SQL-first workflow).
- **Analysis**: Python (pandas, numpy, matplotlib / seaborn / plotly).
- **Dashboard**: Power BI (primary) or Tableau, connected to the SQL views.
- **Version control**: Git + GitHub.

Everything is designed to reflect the kind of work expected in grocery / FMCG analytics roles: working with **large transactional datasets**, writing robust SQL, performing **trend and behaviour analysis**, and communicating insights through dashboards and clear documentation.

---

## 8. Roadmap

1. **Week 1 – Setup & data understanding**
   - Download Instacart tables from Kaggle.
   - Create schema map and data dictionary.

2. **Week 2 – Data preparation & validation**
   - Load into a SQL engine.
   - Run row-count, key-uniqueness, null and join checks.

3. **Week 3 – Analysis**
   - Build customer, basket, category and timing metrics.
   - Create RFM-style segments and at-risk segments.

4. **Week 4 – Dashboard & storytelling**
   - Build the dashboard on top of SQL views.
   - Write insight summary and recommendations.
   - Add screenshots and documentation to this repo.
