# Customer Segmentation & Lifetime Value (LTV) Analysis

## Business Problem
Marketing teams need to understand **which customers drive the highest lifetime value**
and whether acquisition spend is justified across different customer segments.

This analysis answers:
- Which customer segments generate the highest LTV?
- How efficient is acquisition spend (CAC vs LTV)?
- Where should marketing focus acquisition and retention efforts?

---

## Data
Simulated, anonymized B2C customer-level data including:
- Total number of orders
- Total revenue generated
- Acquisition cost
- Recency of purchase (days since last purchase)

Dataset represents an ecommerce / DTC business model.

---

## Analysis Approach
- SQL-first analysis to calculate:
  - Average Order Value (AOV)
  - Customer Lifetime Value (LTV)
  - CAC to LTV ratios
- Customers segmented using behavioral indicators:
  - Order frequency
  - Revenue contribution
  - Recency
- Light Python used for summary tables and visualization

---

## Key Insights
- A small subset of customers drives a disproportionate share of total revenue
- High-LTV customers show significantly better CAC efficiency
- Recently active repeat customers outperform one-time buyers by 2–3x in LTV
- Some low-LTV segments consistently fail to recover acquisition costs

---

## Recommendations
- Prioritize acquisition strategies that resemble high-LTV customer profiles
- Shift retention spend toward repeat and recently active customers
- Deprioritize or cap acquisition bids for low-LTV segments
- Use LTV-based bidding rather than CPA-only optimization

---

## Tools Used
- SQL (segmentation, LTV & CAC calculations)
- Python (pandas, matplotlib for summaries)

