# ASOS Product Inventory & Phantom Revenue Analysis

An exploratory data analysis (EDA) and inventory optimisation project examining ASOS product catalogues to quantify **phantom revenue** (missed sales due to out-of-stock sizes), evaluate brand-level stockout patterns, and provide data-driven retail strategies.

---

## 📋 Project Overview

Inventory stockouts represent a silent killer of retail conversion rates and customer lifetime value. This project processes a product dataset (`products_asos.csv`) to:
1. **Extract and normalise brand identifiers** from unstructured product descriptions using regex/string parsing heuristics and custom mapping dictionaries.
2. **Calculate "Phantom Revenue" and Stockout Rates** by parsing item-level size availability strings (e.g. identifying items with "out of stock" variants).
3. **Segment brands into strategic performance quadrants** using bivariate analysis (`Average Price` vs. `Stockout Rate`), weighted by estimated lost revenue bubbles.
4. **Deliver actionable retail recommendations** to protect high-margin inventory, investigate high-revenue outliers, and streamline SKU management.

---

## 🛠️ Tech Stack & Dependencies

*   **Language:** Python 3.x
*   **Libraries:**
    *   `pandas` — Data manipulation, cleaning, and aggregation
    *   `numpy` — Numerical operations
    *   `matplotlib` — Visualisation and scatter plot styling
    *   `seaborn` — Advanced statistical plotting and bubble sizing

---

## ⚙️ Methodology & Technical Workflow

### 1. Data Cleaning & Preparation
*   Coerced price fields to numeric types and dropped null price entries (with documented stakeholder investigation assumptions).
*   Engineered a brand extraction function (`get_brand`) to parse vendor names from string descriptions, followed by a robust normalisation mapping dictionary to unify brand names (e.g., `New` $\rightarrow$ `New Look`, `TopshopWelcome` $\rightarrow$ `Topshop`).
*   Filtered for active brands with statistically meaningful representation (> 5 occurrences globally, > 10 occurrences for aggregation modelling).

### 2. Phantom Revenue & Stockout Calculation
The script parses comma-separated size strings to determine stockout exposure:
$$\text{Stockout Rate} = \frac{\text{Count of Out-of-Stock Sizes}}{\text{Total Available Sizes}}$$

$$\text{Lost Revenue (Phantom Revenue)} = \text{Price} \times \text{Stockout Count}$$

### 3. Quadrant Scatter Analysis
Brands are aggregated by average price, mean stockout rate, total lost revenue, and SKU count. A custom Seaborn scatter plot maps these dimensions with reference thresholds ($\text{Average Price} = 40$, $\text{Stockout Rate} = 0.4$) to isolate four distinct operational zones.

---

## 📊 Key Findings & Insights

![Brand Strategy Scatter Plot](scatterplot.png)

*   **Top-Right Quadrant (High Price, High Stockout Rate):** 
    *   *Brands:* TopshopLove, Pull&BearThrow, Mango, VilaAll, Naked.
    *   *Insight:* Mid-to-premium lines experiencing high stockout velocity. These represent critical tiers where inventory availability must be protected to capture higher-margin sales.
*   **Top-Left Quadrant (Low Price, High Stockout Rate):**
    *   *Insight:* Features a high density of data points without single isolated outliers, pointing to a broad, systemic pattern of frequent stockouts across lower-priced items.
*   **Bottom-Right Quadrant (High Price, Low Stockout Rate):**
    *   *Insight:* Houses a massive revenue outlier near an average price of 46 and a stockout rate of 0.28, accounting for a significant lost revenue bracket (approaching 320,000–400,000). 
*   **Bottom-Left Quadrant (Low Price, Low Stockout Rate):**
    *   *Insight:* Heavily populated cluster of low-priced, lower-stake SKUs with minimal individual financial impact per stockout incident.

---

## 💡 Strategic Recommendations

1.  **Prioritize High-Revenue Outlier Investigation:** Immediately investigate the massive revenue cluster located around an average price of 46 and a stockout rate of 0.28 to recover high-bracket lost revenue.
2.  **Protect Inventory for High-Value, High-Stockout Brands:** Tighten replenishment cycles for mid-to-higher priced lines in the top-right quadrant (TopshopLove, Mango, Pull&BearThrow, VilaAll, Naked) to eliminate missed high-margin baskets.
3.  **Streamline Low-End SKU Management:** Monitor aggregate margin erosion across high-volume, low-priced stockout clusters in the bottom-left quadrant.
4.  **Audit Pricing and Stockout Thresholds Across Premium Lines:** Examine why ultra-premium lines maintain lower stockout rates to verify whether capital is tied up in slow-moving inventory.

---
