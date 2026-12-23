# Dunnhumby — The Complete Journey: Dataset Understanding Guide

This guide explains the **Dunnhumby — The Complete Journey** dataset in simple, beginner-friendly language for all three NexusAI engineers (`M1`, `M2`, `M3`). Every example and number below is verified directly against our 8 CSV files in `data/raw/`.

---

## 1. What Is This Dataset & What Business Problem Does It Represent?

**Dunnhumby — The Complete Journey** is a real-world **grocery retail** dataset tracking **2,500 frequent-shopper households** over roughly **two years** (`DAY` `1` to `711`, `WEEK_NO` `1` to `102`) across **582 stores** and **92,339 products**.

**The Real-World Business Problem:**
A retail business wants to understand:
- What products sell together, when demand rises or drops, and how much to restock.
- Which customers shop frequently, spend the most, or are at risk of leaving.
- Whether loyalty discounts, in-store displays, weekly mailers, and coupons actually increase sales.

This matches **NexusAI's** goal: turning raw retail transactions and catalog data into dashboards, demand forecasts, customer segments, restocking plans, and what-if simulations.

---

## 2. Overview of All 8 CSV Files (Granularity & Purpose)

| File | Rows | Why It Exists | What **One Row** Represents (Granularity) |
| :--- | :--- | :--- | :--- |
| `transaction_data.csv` | 2,595,732 | Core point-of-sale register history | One product line item inside one shopping basket (`BASKET_ID` + `PRODUCT_ID`) |
| `product.csv` | 92,353 | Product catalog & hierarchy | One unique product (`PRODUCT_ID`) |
| `hh_demographic.csv` | 801 | Household profile information | One household (`household_key`) — available for 801 of the 2,500 households |
| `causal_data.csv` | 36,786,524 | Store-level weekly marketing exposure | One product in one store during one week (`PRODUCT_ID` + `STORE_ID` + `WEEK_NO`) |
| `campaign_desc.csv` | 30 | Master schedule of marketing campaigns | One marketing campaign (`CAMPAIGN`) with start/end days and type |
| `campaign_table.csv` | 7,208 | Tracks which households received which campaigns | One household-campaign assignment (`household_key` + `CAMPAIGN`) |
| `coupon.csv` | 124,548 | Maps coupons to eligible products and campaigns | One coupon-product-campaign link (`COUPON_UPC` + `PRODUCT_ID` + `CAMPAIGN`) |
| `coupon_redempt.csv` | 2,318 | Logs coupons redeemed under tracked campaigns | One coupon redemption by a household on a day (`household_key` + `DAY` + `COUPON_UPC` + `CAMPAIGN`) |

---

## 3. Core Retail Terms (Simple Definitions)

- **Household (`household_key`):** A customer account / loyalty card (may represent one person or a family).
- **Basket (`BASKET_ID`):** One single checkout trip at a store (like one paper receipt). One basket can contain 1 to 100+ items.
- **Transaction (Row in `transaction_data.csv`):** One line item on that receipt (one `PRODUCT_ID` inside a `BASKET_ID`).
- **Product (`PRODUCT_ID`):** A specific SKU (e.g., `16 OZ` milk vs. `9 OZ` lunchmeat).
- **Store (`STORE_ID`):** A physical retail store location.
- **Campaign (`CAMPAIGN`):** A targeted marketing event (`TypeA`, `TypeB`, `TypeC`) sent to selected households over a date window.
- **Coupon (`COUPON_UPC`):** A discount voucher tied to specific products inside a campaign.
- **Promotion / Causal (`display`, `mailer`):** Store-wide visibility (end-cap display, weekly flyer/mailer) recorded per product, store, and week.

---

## 4. Column-by-Column Reference (Actual Column Names)

### A. `transaction_data.csv`
| Column | Meaning |
| :--- | :--- |
| `household_key` | Unique ID of the shopping household (`1`–`2500`) |
| `BASKET_ID` | Unique ID of the checkout trip/receipt (`26984851472`–`42305362535`) |
| `DAY` | Relative day number of purchase (`1`–`711`) |
| `PRODUCT_ID` | Unique ID of the purchased product |
| `QUANTITY` | Number of units purchased (`0` to `89,638`; note fuel outliers) |
| `SALES_VALUE` | Dollars received by the retailer at the register (`0.0` to `840.0`) |
| `STORE_ID` | Unique ID of the store (`1`–`34280`, 582 unique stores) |
| `RETAIL_DISC` | Loyalty card / retail discount applied (negative = discount; 36 rare positive rows) |
| `TRANS_TIME` | Time of day in `HHMM` format (`0`–`2359`, e.g., `1115` = 11:15 AM) |
| `WEEK_NO` | Relative week number (`1`–`102`) |
| `COUPON_DISC` | Manufacturer coupon discount (negative or `0.0`) |
| `COUPON_MATCH_DISC` | Retailer's matching discount on a coupon (negative or `0.0`) |

### B. `product.csv`
| Column | Meaning |
| :--- | :--- |
| `PRODUCT_ID` | Primary key for the product |
| `MANUFACTURER` | Numeric code for the product's manufacturer |
| `DEPARTMENT` | High-level store department (e.g., `GROCERY`, `MEAT-PCKGD`, `DRUG GM`) |
| `BRAND` | `National` or `Private` (store brand) |
| `COMMODITY_DESC` | Mid-level product category (e.g., `LUNCHMEAT`, `MILK BY-PRODUCTS`) |
| `SUB_COMMODITY_DESC` | Detailed sub-category (e.g., `ICE - CRUSHED/CUBED`) |
| `CURR_SIZE_OF_PRODUCT` | Package size text (e.g., `9 OZ`, `22 LB`; blank `' '` on ~30.6k rows) |

### C. `hh_demographic.csv`
| Column | Meaning |
| :--- | :--- |
| `household_key` | Primary key linking to `transaction_data.csv` |
| `AGE_DESC` | Age bracket of head of household (e.g., `45-54`, `65+`) |
| `MARITAL_STATUS_CODE` | Marital status code (e.g., `A`, `B`, `U`) |
| `INCOME_DESC` | Household income bracket (e.g., `25-34K`, `35-49K`) |
| `HOMEOWNER_DESC` | `Homeowner`, `Renter`, etc. |
| `HH_COMP_DESC` | Household composition (e.g., `2 Adults Kids`, `2 Adults No Kids`) |
| `HOUSEHOLD_SIZE_DESC` | Number of people (`1`, `2`, ..., `5+`) |
| `KID_CATEGORY_DESC` | Number of children (`None/Unknown`, `1`, `2`, `3+`) |

### D. `causal_data.csv`, `campaign_desc.csv`, `campaign_table.csv`, `coupon.csv`, `coupon_redempt.csv`
- **`causal_data.csv`:** `PRODUCT_ID`, `STORE_ID`, `WEEK_NO`, `display` (in-store display location code, `'0'` = none), `mailer` (weekly ad mailer code, `'0'` = none, `'A'`, etc.).
- **`campaign_desc.csv`:** `DESCRIPTION` (`TypeA`, `TypeB`, `TypeC`), `CAMPAIGN` (ID), `START_DAY`, `END_DAY`.
- **`campaign_table.csv`:** `DESCRIPTION`, `household_key`, `CAMPAIGN`.
- **`coupon.csv`:** `COUPON_UPC`, `PRODUCT_ID`, `CAMPAIGN`.
- **`coupon_redempt.csv`:** `household_key`, `DAY`, `COUPON_UPC`, `CAMPAIGN`.

---

## 5. Keys & How the 8 Datasets Connect

```mermaid
erDiagram
    hh_demographic ||--o{ transaction_data : "household_key (partial: 801 of 2500)"
    product ||--o{ transaction_data : "PRODUCT_ID (many-to-one)"
    causal_data }o--|| product : "PRODUCT_ID"
    transaction_data }o--o| causal_data : "(PRODUCT_ID, STORE_ID, WEEK_NO)"
    campaign_desc ||--o{ campaign_table : "CAMPAIGN"
    campaign_desc ||--o{ coupon : "CAMPAIGN"
    campaign_desc ||--o{ coupon_redempt : "CAMPAIGN"
    product ||--o{ coupon : "PRODUCT_ID"
    hh_demographic ||--o{ campaign_table : "household_key"
    hh_demographic ||--o{ coupon_redempt : "household_key"
```

- **Primary Keys (PK):** `product(PRODUCT_ID)`, `hh_demographic(household_key)`, `campaign_desc(CAMPAIGN)`.
- **Composite Keys:** `transaction_data(BASKET_ID, PRODUCT_ID)` (unique per receipt line), `causal_data(PRODUCT_ID, STORE_ID, WEEK_NO)`.
- **Join Warning:** Joining `transaction_data` → `product` is **many-to-one** (safe). Joining `transaction_data` → `coupon` on `PRODUCT_ID` alone is **many-to-many** and would multiply rows and inflate revenue!

---

## 6. Real Example From the Dataset

On **`DAY = 1`** (`WEEK_NO = 1`) at **`TRANS_TIME = 1115`** (11:15 AM) in **`STORE_ID = 324`**, **Household `718`** (`AGE_DESC: 45-54`, `INCOME_DESC: 25-34K`, `Homeowner`, `2 Adults Kids`, `5+` people) checked out **`BASKET_ID = 26985360571`** with 85 items. Here are 4 real rows from that basket:

| `PRODUCT_ID` | Product (`COMMODITY_DESC` / Size / Brand) | `QUANTITY` | `SALES_VALUE` | `RETAIL_DISC` | `COUPON_DISC` | `COUPON_MATCH_DISC` |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `830503` | `LUNCHMEAT` (9 OZ, National) | 1 | \$2.99 | -\$1.00 | -\$1.00 | \$0.00 |
| `840664` | `CANDY - PACKAGED` (blank size, National) | 1 | \$0.55 | \$0.00 | \$0.00 | \$0.00 |
| `844685` | `DINNER MXS:DRY` (6.5 OZ, Private) | 2 | \$1.98 | -\$1.60 | \$0.00 | \$0.00 |
| `855325` | `MILK BY-PRODUCTS` (16 OZ, National) | 1 | \$1.10 | -\$0.69 | -\$0.40 | -\$0.40 |

**How to Read This:**
- For `855325` (Milk By-Products), the retailer received **`$1.10`** (`SALES_VALUE`) after applying a **`$0.69`** loyalty discount (`RETAIL_DISC`), a **`$0.40`** manufacturer coupon (`COUPON_DISC`), and a **`$0.40`** store coupon match (`COUPON_MATCH_DISC`).
- Notice `coupon_redempt.csv` has **0** rows for Household `718` on `DAY = 1` because `coupon_redempt.csv` only tracks the 30 Dunnhumby campaigns (which start later), whereas `transaction_data.csv` records *every* register coupon.

---

## 7. Why Certain Records Have Zero or Negative Values

- **Negative `RETAIL_DISC`, `COUPON_DISC`, `COUPON_MATCH_DISC`:** Discounts are stored as negative numbers by design (e.g., `-1.00` means `$1.00` off).
- **36 Rare `RETAIL_DISC > 0` Rows:** Likely price-adjustment or discount-reversal entries; flag for review in Phase 1B.
- **`QUANTITY == 0` (`14,466` rows) & `SALES_VALUE == 0` (`18,850` rows):** Frequently linked to `COUPON/MISC ITEMS` or 100%-discounted items. Keep for financial totals, filter `QUANTITY > 0` when modeling unit demand.
- **Zero Negative `QUANTITY` or `SALES_VALUE`:** Verified `0` rows have `< 0` for either column.

---

## 8. How This Dataset Supports NexusAI Features

| NexusAI Feature | How Dunnhumby Supports It |
| :--- | :--- |
| **Analytics Dashboard (MVP)** | Revenue, basket size, department/category sales, discount rates across `WEEK_NO` 1–102 |
| **Sales & Demand Forecasting (MVP)** | 102 weeks of product/store/category history (`WEEK_NO`, `QUANTITY`, `SALES_VALUE`) |
| **RFM Customer Segmentation (MVP)** | `household_key` + `DAY` (Recency) + `BASKET_ID` (Frequency) + `SALES_VALUE` (Monetary) |
| **Decision Simulation (8.6)** | Real `RETAIL_DISC`, `COUPON_DISC`, `display`, and `mailer` signals for promo/price what-if analysis |

---

## 9. Verified Facts vs. Limitations & Assumptions

- **Verified Facts:**
  - `hh_demographic.csv` covers **801** of **2,500** households (~45.7% of the first 50k transactions). Missing demographics are normal panel limits, not errors.
  - `WEEK_NO = 102` has only 6 days (`DAY` 706–711), making it a partial final week.
  - Extreme `QUANTITY` values (up to `89,638`) come from `GASOLINE-REG UNLEADED`.
- **Missing Business Information (To Synthesize After Phase 1A):**
  - **Calendar Dates:** `DAY` and `WEEK_NO` are relative integers—never treat synthetic dates as historical truth.
  - **Inventory, Suppliers & Policy PDFs:** Current stock-on-hand, safety stock, supplier names, lead times, and supplier agreement PDFs (for RAG) do not exist in Dunnhumby and will be synthetically generated using matching `PRODUCT_ID` / `MANUFACTURER` keys in a later step.
  - **License Check (Pending):** Verify Dunnhumby dataset terms/attribution before any public demo or deployment.
