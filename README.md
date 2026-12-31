
# The Discount Trap: Diagnosing Margin Compression & Holiday Profit Leaks

An executive Power BI investigation into a 150,000-row, 5-table e-commerce dataset structured in a **Star Schema**. This case study pinpoints *where* profit leaks between Gross Sales and Gross Profit—and isolates the exact promotional and category levers driving margin compression.

![Dashboard Preview](./dashboard-screenshot.png)

---

## Executive Summary

Out of **$206.34M** in Gross Sales, **$35.65M** (17%) was lost to discounts and **$109.70M** went to Cost of Goods Sold (**64.27%**), leaving **$60.99M** in True Gross Profit (**35.73%** Gross Margin).

| Metric | Value | Notes |
| :--- | :---: | :--- |
| **Gross Sales** | $206.34M | Pre-discount total |
| **Total Discounts** | $35.65M | 17% average rate |
| **True Net Sales** | $170.69M | Excludes returns (6.5% / 9K orders) |
| **True Gross Profit** | $60.99M | Net Sales minus COGS |
| **Gross Margin %** | 35.73% | Storewide average |
| **COGS %** | 64.27% | Storewide average |

---

## Key Findings

### 1. Holiday Discounts Drove Volume While Leaving Profit Flat
* **July (21% discounts)** and **Nov/Dec (29–30% discounts)** pushed monthly net sales past **$20M/mo**.
* Despite the revenue surge, gross margin compressed to **25%** and monthly gross profit stayed virtually flat near **$5M/mo**.

### 2. Electronics Leads Total Profit Dollars—With the Worst Margin
* **Electronics** generates the largest total gross profit (**$9.9M** on **$36.95M** net sales), making it look like the top performer at first glance.
* However, it carries the worst cost structure in the catalog: **73.19% COGS %** (**26.81% Gross Margin**).
* Checking unit volume reveals Electronics is *not* a warehouse-flooding volume play—it sits mid-pack at **55.5K units** (behind **Sports & Outdoors** at 65K and **Office Supplies** at 57.5K). That makes it a **high-ticket category ($665/unit avg)**, where blanket percentage discounts erase disproportionately large cash dollars per order.
* **Automotive, Jewelry, and Home Appliances** also exceed **65% COGS %**.

### 3. Healthy-Margin Categories Are Under-Leveraged
* **Grocery** (**53.69% COGS %**, 46.3% margin) and **Office Supplies** (55% COGS %, 45% margin) retain far more profit per sales dollar than Electronics.

### 4. What Was Ruled Out: Marketing Channels
To test whether specific acquisition channels were fueling the discount or return leak, all 10 channels were audited side-by-side:
* **Discount Rate %:** ranged from **17.03%** (Direct) to **17.53%** (TikTok) — a **0.50%** spread.
* **Return Rate %:** ranged from **6.61%** (Referral) to **7.06%** (Direct) — a **0.45%** spread.

Because there was no meaningful variance, channel charts were **deliberately omitted** from the final dashboard to keep the executive view focused on actionable levers.

---

## Recommendations

1. **Cap Blanket Holiday Promos:** Move away from storewide 29–30% Nov/Dec and 21% July markdowns. Shift to targeted promotions or minimum-spend thresholds that protect gross profit dollars.
2. **Protect High-Ticket Electronics:** Exclude Electronics from deep percentage-off promos, audit/renegotiate the highest-COGS SKUs, or bundle devices with high-margin add-ons (such as Office Supplies) instead of cutting unit prices directly.
3. **Shift Demand to Efficient Categories:** Reallocate promotional focus toward **Grocery** and **Office Supplies**, where every incremental dollar of revenue converts at a significantly healthier margin (45–46%).

---

## Dashboard Design & Methodology

* **Data Model:** 5-file, 150k-row e-commerce dataset organized in a **Star Schema** in Power BI Desktop.
* **Data Hygiene:** Returned orders (6.5%) were excluded from **True Net Sales** and **True Gross Profit** calculations; `Total Units` reflects raw `SUM(order_items[quantity])` for directional category comparisons.
* **Visual Restraint:** Built as a single custom-sized executive page with 4 top-line KPI cards, 1 monthly combo chart (*Promo Timing*), and 1 scatter chart (*Fix vs. Nurture by Category*). Color is reserved functionally—using muted blues for healthy margins and coral exclusively for discount spikes and high-COGS categories.

---

## Limitations & Next Steps

* **Category-Level View:** Analysis was conducted at the `product_category` level rather than individual SKU level; a natural follow-up is isolating the worst-performing SKUs inside Electronics for repricing or vendor renegotiation.
* **Single-Period Baseline:** No multi-year YoY benchmark is included.
* **Synthetic Data Characteristics:** The flat distribution across all 10 marketing channels reflects uniform synthetic generation rather than real-world channel behavior.

---

## Tools Used
* **Power BI Desktop** (Star Schema Modeling, DAX, Executive Dashboard Design)
