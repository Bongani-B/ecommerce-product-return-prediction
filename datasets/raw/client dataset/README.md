# STADIOalot — Order Return Risk: Data Extract

Six tables covering Apparel and Footwear orders placed between January 2025 and June 2026. `order_item_id` / `item_id` is the primary join key across orders, returns, clickstream and delivery. Dates are `YYYY-MM-DD`. All monetary values are ZAR, plain decimals (no currency symbol). Ratings are on a 1-5 scale. Rate fields range 0-1.

## Files

### `1_orders_transactions.csv`
Item-level order records with pricing and discounts.  
Rows: 14,266

| Column | Description |
|---|---|
| `order_item_id` | String |
| `customer_id` | String |
| `order_date` | Date |
| `sku` | String |
| `product_id` | String |
| `seller_id` | String |
| `unit_price` | Numeric |
| `discount_amount` | Numeric |
| `final_price` | Numeric |

### `2_product_catalogue.csv`
Apparel and Footwear product variants (SKU level).  
Rows: 4,561

| Column | Description |
|---|---|
| `sku` | String |
| `product_id` | String |
| `category` | Categorical |
| `subcategory` | Categorical |
| `size` | Categorical |
| `size_standard` | Categorical |
| `colour` | Categorical |
| `fit_type` | Categorical |
| `product_rating` | Numeric |
| `review_count` | Integer |

### `3_returns.csv`
Return outcome per ordered item. `returned` is the target variable.  
Rows: 14,238

| Column | Description |
|---|---|
| `return_id` | String |
| `item_id` | String |
| `returned` | Boolean |
| `return_date` | Date |
| `return_reason` | Categorical |
| `item_condition` | Categorical |
| `refund_amount` | Numeric |
| `refund_outcome` | Categorical |

### `4_clickstream_search.csv`
Session-level browsing, search and basket interaction.  
Rows: 19,221

| Column | Description |
|---|---|
| `session_id` | String |
| `customer_id` | String |
| `item_id` | String |
| `sku` | String |
| `search_query` | String |
| `product_views` | Integer |
| `basket_adds` | Integer |
| `basket_removals` | Integer |
| `size_views` | Integer |
| `review_views` | Integer |
| `abandoned` | Boolean |
| `session_date` | Date |

### `5_seller_performance.csv`
Marketplace seller performance metrics as at extract date.  
Rows: 168

| Column | Description |
|---|---|
| `seller_id` | String |
| `seller_rating` | Numeric |
| `return_rate` | Numeric |
| `shipping_time_days` | Numeric |
| `late_rate` | Numeric |
| `complaint_rate` | Numeric |
| `seller_status` | Categorical |

### `6_delivery_logistics.csv`
Shipment promise-vs-actual delivery and outcome.  
Rows: 14,238

| Column | Description |
|---|---|
| `shipment_id` | String |
| `item_id` | String |
| `promised_date` | Date |
| `delivery_date` | Date |
| `on_time` | Boolean |
| `attempts` | Integer |
| `outcome` | Categorical |
| `delivery_type` | Categorical |
| `delivery_region` | Categorical |

## Data quality notes

This is an extract from live operational systems and has **not** been cleaned. Expect:

- Missing values in optional / conditionally-populated fields
- Inconsistent casing and stray whitespace in some free-text and categorical fields
- A small number of duplicate records
- Occasional out-of-range or implausible values from data-capture errors
- Some date fields captured in inconsistent formats

**Target:** `returned` in `3_returns.csv`.

**Leakage warning:** `return_date`, `return_reason`, `item_condition`, `refund_amount`, `refund_outcome` and the delivery outcome fields are only known after the order. Only `on_time` / delivery data is available immediately after purchase, not at the point of purchase.

_Synthetic data supplied for the CAP182 capstone project. Not real client data._