# Dining

Restaurant payments, app food orders, order lines, menu products and price history. Behind the Dining dashboard.

## Which table answers what

| Question | Table | Grain |
|---|---|---|
| Revenue, refunds, number of paid orders, by restaurant / day / payment source | `FACT_DINING_TRANSACTIONS` | one payment |
| Delivery vs pickup, order stage, ratings, fulfilment times, tips, tax, discount | `FACT_DINING_ORDERS` | one app order |
| What was sold: products, categories, quantities | `FACT_DINING_ORDERS_PRODUCTS` | one order line |
| Modifiers chosen (size, add-ons) | `FACT_DINING_VARIANTS_OPTIONS` | one selected option on an order line |
| Menu price changes | `PRODUCT_PRICE_EVOLUTION` | one price version of a product |

`FACT_DINING_TRANSACTIONS` is the union of three payment sources, told apart by `SOURCE_ID` (→ `DIM_PAYMENTS_METHOD`): `2` visa = Paymob card terminal at the restaurant, `3` app = wallet payment for an app order, `4` counter = wallet payment taken at the counter. Only app payments have an order behind them: `FACT_DINING_ORDERS`, `_ORDERS_PRODUCTS` and `_VARIANTS_OPTIONS` cover source 3 alone. Total revenue therefore comes from `FACT_DINING_TRANSACTIONS`; product-level figures describe app orders, a subset.

## Join map

```
FACT_DINING_TRANSACTIONS.TRANSACTION_ID  = FACT_DINING_ORDERS.TRANSACTION_ID          (app payments only)
FACT_DINING_ORDERS.TRANSACTION_ID        = FACT_DINING_ORDERS_PRODUCTS.TRANSACTION_ID  (1 order : n lines)
FACT_DINING_ORDERS_PRODUCTS.TRANSACTION_ID + PRODUCT_ID ~ FACT_DINING_VARIANTS_OPTIONS (line : n options)

all four facts   .TRANSACTION_CREATED_AT -> DIM_DATE.DATE_KEY
                 .TRANSACTION_TYPE_ID / _STATUS_ID -> DIM_TRANSACTIONS_TYPES / _STATUS
                 .MEMBER_ID              -> DIM_MEMBERS.MEMBER_SK   (NULL on card payments)
order facts      .RESTAURANT_ID          -> DIM_RESTAURANTS.RESTAURANT_SK
                 .DELIVERY_METHOD_ID     -> DIM_DELIVERY_METHOD      (1 pickup, 2 delivery)
                 .DINING_STAGE_ID        -> DIM_DINING_STAGES
                 .PAYMENT_METHOD_ID / _MEDIUM_ID -> DIM_PAYMENTS_METHOD / _MEDIUM
line facts       .PRODUCT_ID             -> DIM_PRODUCTS.PRODUCT_SK
                 .CATEGORY_ID            -> DIM_CATEGORIES.CATEGORY_SK
FACT_DINING_VARIANTS_OPTIONS.VARIANT_ID / VARIANT_OPTION_ID -> DIM_VARIANTS.VARIANT_SK / DIM_VARIANTS_OPTIONS.OPTION_SK
FACT_DINING_TRANSACTIONS.SOURCE_ID       -> DIM_PAYMENTS_METHOD.PAYMENT_METHOD_SK
```

The restaurant of a payment is the text column `FACT_DINING_TRANSACTIONS.MERCHANT` (`'BRGR'`, `'FBI'`, `'Twenty Grams'`, …). It has no key to `DIM_RESTAURANTS`, whose `NAME` spells the same outlets differently (`'20 Grams Specialty Coffee'`). Group all-source revenue by `MERCHANT`; use `DIM_RESTAURANTS` only on the order facts.

## Metrics

Aliases: `t` = `FACT_DINING_TRANSACTIONS`, `o` = `FACT_DINING_ORDERS`, `p` = `FACT_DINING_ORDERS_PRODUCTS`. `ok` means `TRANSACTION_STATUS_ID = 1`; purchase is `TRANSACTION_TYPE_ID = 1`, refund is `2`. All are dated by `TRANSACTION_CREATED_AT`.

| Metric | Definition | SQL expression |
|---|---|---|
| Total Purchased Orders | Successful purchase payments | `COUNT(DISTINCT IFF(t.TRANSACTION_TYPE_ID = 1 AND t.TRANSACTION_STATUS_ID = 1, t.TRANSACTION_ID, NULL))` |
| Total Refunded Orders | Successful refund payments | same with `TRANSACTION_TYPE_ID = 2` |
| Net Number of Orders | Purchases minus refunds, as row counts | `COUNT_IF(t.TRANSACTION_TYPE_ID = 1 AND ok) - COUNT_IF(t.TRANSACTION_TYPE_ID = 2 AND ok)` |
| Total Purchased Revenue | Value of successful purchases | `SUM(IFF(t.TRANSACTION_TYPE_ID = 1 AND ok, t.AMOUNT, 0))` |
| Total Refunded Revenue | Value of successful refunds | `SUM(IFF(t.TRANSACTION_TYPE_ID = 2 AND ok, t.AMOUNT, 0))` |
| Net Purchased Revenue | Purchased minus refunded, on payments with a resolved restaurant | Total Purchased Revenue − Total Refunded Revenue, `WHERE t.MERCHANT IS NOT NULL` |
| Number of Delivered Orders | App orders delivered (not picked up) with a successful purchase | `COUNT(DISTINCT o.TRANSACTION_ID)` where `o.DELIVERY_METHOD_ID = 2 AND o.TRANSACTION_TYPE_ID = 1 AND o.TRANSACTION_STATUS_ID = 1` |
| Total Delivery Amount | Delivery fees on those orders | `SUM(o.DELIVERY_FEES)` under the same filter |
| % Delivery Orders | Delivered orders over all purchased orders (all payment sources) | Number of Delivered Orders / Total Purchased Orders |
| Product Total Revenue NET | Line value of purchases minus line value of refunds | `SUM(IFF(p.TRANSACTION_TYPE_ID = 1, p.TOTAL_PRICE, -p.TOTAL_PRICE))` where `p.TRANSACTION_TYPE_ID IN (1, 2) AND p.TRANSACTION_STATUS_ID = 1` |
| Product Total Quantity GROSS | Units on purchase lines; refunds are not subtracted | `SUM(p.QUANTITY)` where purchase and ok |
| Product Orders Count | Orders containing the product | `COUNT(DISTINCT p.TRANSACTION_ID)` where purchase and ok |
| Product Average Price Per Unit | Net line revenue per unit | Product Total Revenue NET / Product Total Quantity GROSS |
| Products with Price Changes | Products whose current price differs from their first price | `COUNT(DISTINCT PRODUCT_NAME)` on `PRODUCT_PRICE_EVOLUTION` where `IS_CURRENT_VERSION AND CHANGE_FROM_BASE <> 0` |
| Initial Price / Latest Price | First and current price | `AVG(BASE_PRICE)` / `AVG(PRICE)` on `PRODUCT_PRICE_EVOLUTION` where `IS_CURRENT_VERSION` |

Revenue asked "by product" is Product Total Revenue NET. Net Purchased Revenue is payment-level and cannot be split by product.

## Reference queries

Monthly dining KPIs by restaurant:

```sql
SELECT d.YEAR, d.MONTH, t.MERCHANT,
       COUNT(DISTINCT IFF(t.TRANSACTION_TYPE_ID = 1, t.TRANSACTION_ID, NULL))  AS total_purchased_orders,
       COUNT_IF(t.TRANSACTION_TYPE_ID = 1) - COUNT_IF(t.TRANSACTION_TYPE_ID = 2) AS net_number_of_orders,
       SUM(IFF(t.TRANSACTION_TYPE_ID = 1, t.AMOUNT, 0))                         AS total_purchased_revenue,
       SUM(IFF(t.TRANSACTION_TYPE_ID = 2, t.AMOUNT, 0))                         AS total_refunded_revenue,
       SUM(IFF(t.TRANSACTION_TYPE_ID = 1, t.AMOUNT, -t.AMOUNT))                 AS net_purchased_revenue
FROM DATA_WAREHOUSE.FACT_DINING_TRANSACTIONS t
JOIN DATA_WAREHOUSE.DIM_DATE d ON d.DATE_KEY = t.TRANSACTION_CREATED_AT
WHERE t.TRANSACTION_STATUS_ID = 1
  AND t.TRANSACTION_TYPE_ID IN (1, 2)
  AND t.MERCHANT IS NOT NULL
  AND t.TRANSACTION_CREATED_AT BETWEEN 20260901 AND 20260930
GROUP BY d.YEAR, d.MONTH, t.MERCHANT
ORDER BY net_purchased_revenue DESC;
```

Delivery share for a period:

```sql
WITH paid AS (
    SELECT COUNT(DISTINCT TRANSACTION_ID) AS total_purchased_orders
    FROM DATA_WAREHOUSE.FACT_DINING_TRANSACTIONS
    WHERE TRANSACTION_TYPE_ID = 1 AND TRANSACTION_STATUS_ID = 1
      AND TRANSACTION_CREATED_AT BETWEEN 20260901 AND 20260930
), delivered AS (
    SELECT COUNT(DISTINCT TRANSACTION_ID) AS delivered_orders,
           SUM(DELIVERY_FEES)             AS total_delivery_amount
    FROM DATA_WAREHOUSE.FACT_DINING_ORDERS
    WHERE DELIVERY_METHOD_ID = 2 AND TRANSACTION_TYPE_ID = 1 AND TRANSACTION_STATUS_ID = 1
      AND TRANSACTION_CREATED_AT BETWEEN 20260901 AND 20260930
)
SELECT delivered_orders, total_delivery_amount, total_purchased_orders,
       delivered_orders / NULLIF(total_purchased_orders, 0) AS pct_delivery_orders
FROM paid CROSS JOIN delivered;
```

Top products of a restaurant (app orders):

```sql
SELECT r.NAME AS restaurant, c.NAME AS category, pr.NAME AS product,
       SUM(IFF(p.TRANSACTION_TYPE_ID = 1, p.TOTAL_PRICE, -p.TOTAL_PRICE)) AS product_total_revenue_net,
       SUM(IFF(p.TRANSACTION_TYPE_ID = 1, p.QUANTITY, 0))                 AS product_total_quantity_gross,
       COUNT(DISTINCT IFF(p.TRANSACTION_TYPE_ID = 1, p.TRANSACTION_ID, NULL)) AS product_orders_count
FROM DATA_WAREHOUSE.FACT_DINING_ORDERS_PRODUCTS p
JOIN DATA_WAREHOUSE.DIM_PRODUCTS pr    ON pr.PRODUCT_SK   = p.PRODUCT_ID
JOIN DATA_WAREHOUSE.DIM_RESTAURANTS r  ON r.RESTAURANT_SK = p.RESTAURANT_ID
LEFT JOIN DATA_WAREHOUSE.DIM_CATEGORIES c ON c.CATEGORY_SK = p.CATEGORY_ID
WHERE p.TRANSACTION_STATUS_ID = 1 AND p.TRANSACTION_TYPE_ID IN (1, 2)
  AND p.TRANSACTION_CREATED_AT BETWEEN 20260901 AND 20260930
GROUP BY r.NAME, c.NAME, pr.NAME
ORDER BY product_total_revenue_net DESC
LIMIT 20;
```

Revenue mix by payment source:

```sql
SELECT pm.NAME AS payment_source,
       SUM(IFF(t.TRANSACTION_TYPE_ID = 1, t.AMOUNT, -t.AMOUNT)) AS net_revenue,
       COUNT_IF(t.TRANSACTION_TYPE_ID = 1)                      AS purchases
FROM DATA_WAREHOUSE.FACT_DINING_TRANSACTIONS t
JOIN DATA_WAREHOUSE.DIM_PAYMENTS_METHOD pm ON pm.PAYMENT_METHOD_SK = t.SOURCE_ID
WHERE t.TRANSACTION_STATUS_ID = 1 AND t.TRANSACTION_TYPE_ID IN (1, 2)
  AND t.TRANSACTION_CREATED_AT BETWEEN 20260901 AND 20260930
GROUP BY pm.NAME;
```

## Traps

- **Unmapped card terminals.** Card payments from a terminal dbt has not mapped to a restaurant carry `MERCHANT IS NULL`. Net Purchased Revenue drops them; Total Purchased Revenue keeps them. Report the unmapped amount separately when it is material.
- **Card payments have no member.** `MEMBER_ID` is NULL on source 2, so member-level dining spend covers wallet payments only.
- **A restaurant's months.** An outlet that closed or opened mid-year simply has no rows in other months; that is absence, not zero revenue.
- **Order facts repeat the payment's type and status.** Filter `TRANSACTION_TYPE_ID` and `TRANSACTION_STATUS_ID` on the order table itself; no join back to the payment is needed. Refunds show up on the order-line fact (type 2 rows), not as extra rows on `FACT_DINING_ORDERS`.
- **Order timeline columns** (`IN_PREPARATION_AT`, `READY_AT`, `DELIVERED_AT`, …) are timestamps; preparation and delivery durations are `DATEDIFF(minute, …)` between them.

<!-- CATALOG:START (generated by scripts/build.py from the dbt yml; edit the yml, not this block) -->
## Table catalog

Schema `DATA_WAREHOUSE`. Row counts are a OWEST_PRODUCTION snapshot (2026-10-11): use them to spot empty tables, not as facts. `[PII]` marks personal data.

### FACT_DINING_ORDERS — 3,155 rows

One row per food order a member placed in the member app at one restaurant, for example two burgers and a juice for pickup, or a coffee delivered to a pool zone (deduplicated to one row per payment). Built from the app's dining orders joined to their app payment (transactions), the member's rating (dining_ratings) and the order timeline (dining_orders_tracking). The order stage does not tell whether the order was paid: some delivered orders have a failed or pending payment, so keep transaction_status_id = 1, and exclude dining_stage_id = 6 because cancelled orders keep their successful purchase payment (the refund is a separate row in fact_dining_transactions). There is no order total here: take revenue from fact_dining_transactions (all payment sources) or from fact_dining_orders_products.total_price (app orders only); tax, discount, delivery_fees and tips are summable. Only app wallet orders are covered (card and counter payments have no order), and orders still at stage pending are not loaded. Join fact_dining_transactions and fact_dining_orders_products on transaction_id, dim_restaurants on restaurant_id = restaurant_sk. Build: incremental merge on id that reprocesses every order whose order, rating, timeline or payment row changed since the last run, so stage, ratings and payment status stay current.

- `ID` VARCHAR — Row key: hash of the app payment (transactions.id) that paid for the order. One row per order.
- `TRANSACTION_ID` VARCHAR — Wallet payment id in Paymob Sync (transactions.wallet_txn_id); same value as transaction_id in fact_dining_transactions and fact_dining_orders_products. Empty when the payment never reached the wallet, which is the case for failed and pending payments.
- `BRANCH_ID` INT — Club branch of the payment (dim_branches.branch_sk).
- `TRANSACTION_TYPE_ID` INT — Payment type (dim_transactions_types.type_sk). Always 1 = purchase: refunds of cancelled orders are not rows of this table.
- `TRANSACTION_STATUS_ID` INT — Status of the order's payment: 1 success, 2 failed, 3 pending (dim_transactions_status.status_sk). Keep 1 for paid orders; the stage can say delivered while the payment failed.
- `TAX` NUMBER — Tax added from the restaurant's tax setting at order time. Usually 0. Summable.
- `DISCOUNT` NUMBER — Member's personal discount taken off the order, stored as a positive amount. Summable.
- `DELIVERY_FEES` NUMBER — Flat delivery fee charged on delivery orders; 0 for pickup (a few pickup orders still carry one). Summable; feeds Total Delivery Amount.
- `TIPS` NUMBER — Optional tip added at checkout for the delivery waiter. Usually 0. Summable.
- `FOOD_RATE` INT — Member's star rating for the food, 1 to 5. Empty when the order was not rated; 0 = not given, so exclude 0 when averaging.
- `DELIVERY_RATE` INT — Member's star rating for the waiter's delivery, 1 to 5. Empty when the order was not rated; 0 = not rated (normal on pickup orders), so exclude 0 when averaging.
- `PAYMENT_METHOD_ID` INT — How the order was paid (dim_payments_method.payment_method_sk). In practice always 1 = wallet: the few card-paid orders are not loaded.
- `PAYMENT_MEDIUM_ID` INT — Channel of the payment (dim_payments_medium.payment_medium_sk): 1 = app.
- `MODULE_ID` INT — Service area of the payment (dim_modules.module_sk). Always 1 = dining here.
- `MEMBER_ID` VARCHAR — Member who placed and paid for the order (dim_members.member_sk).
- `DELIVERY_METHOD_ID` INT — How the member chose to receive the order: 1 pickup, 2 delivery by a waiter (dim_delivery_method.delivery_method_sk). The choice, not proof of delivery: check dining_stage_id.
- `DINING_STAGE_ID` INT — Order progress (dim_dining_stages.dining_stage_sk): 1 in_preparation, 2 ready_for_pickup, 3 delivery_accepted, 4 delivery_picked_up, 5 delivered (also used to close pickup orders), 6 cancelled. Orders staff never closed stay at an earlier stage.
- `RESTAURANT_ID` VARCHAR — Restaurant the order was placed at (dim_restaurants.restaurant_sk). Empty when the restaurant is not in dim_restaurants: test restaurants and outlets switched off before they were loaded.
- `WAITER_ID` VARCHAR — Waiter who accepted the delivery (dim_waiters.waiter_sk). Empty for pickup orders and deliveries no waiter accepted.
- `READY_AT` TIMESTAMP — When the restaurant marked the order ready, in club local time without time zone. Often empty: staff often skip stages, and some orders have no timeline.
- `DELIVERY_ACCEPTED_AT` TIMESTAMP — When a waiter accepted the delivery. Delivery orders only. Club local time without time zone.
- `DELIVERY_PICKED_AT` TIMESTAMP — When the waiter picked the order up from the restaurant. Delivery orders only. Club local time without time zone.
- `DELIVERED_AT` TIMESTAMP — When the order was marked delivered (handed over, or collected for pickup). Club local time without time zone; empty for orders without a timeline.
- `CANCELLED_AT` TIMESTAMP — When the order was cancelled. Club local time without time zone. Filled on only part of the cancelled orders: find cancellations with dining_stage_id = 6.
- `IN_PREPARATION_AT` TIMESTAMP — When the restaurant started preparing the order. Club local time without time zone. Often empty because stages are skipped.
- `ORDER_TRACKING_CREATED_AT` TIMESTAMP — When the order's timeline row was created, normally when the order was placed (club local time). Empty when the order has no timeline row, and then every stage time is empty too.
- `TRANSACTION_CREATED_AT` INT — Day the order's payment was made (YYYYMMDD; dim_date.date_key). The date the dining dashboards use.
- `CREATED_AT` TIMESTAMP_TZ — When the order was placed (with time zone). Convert to local time before comparing with the stage times above.
- `UPDATED_AT` TIMESTAMP_TZ — When the order last changed, usually its latest stage change (with time zone).

### FACT_DINING_ORDERS_PRODUCTS — 5,658 rows

One row per product line of an app dining order, for example 2 x Cheeseburger on one order; an order with no lines appears once with an empty product. Built from the app's order lines (dining_orders_products) with their order (dining_orders) and its app payment (transactions). total_price and quantity are summable. transaction_type_id is not the payment type here: 1 = line of an order that was not cancelled, 2 = line of a cancelled order. A cancelled order appears only once, as type 2, so product net revenue is SUM(total_price) for type 1 with transaction_status_id = 1; subtracting the type 2 lines, as the dashboard's Product Total Revenue NET does, removes cancelled orders a second time. Keep transaction_status_id = 1, because lines of delivered orders with a failed or pending payment are included. Join dim_products on product_id, dim_categories on category_id and fact_dining_orders on transaction_id. Build: incremental merge on id that reprocesses the lines of every order created or changed since the last run.

- `ID` VARCHAR — Row key: hash of the app payment id and the order line id.
- `TRANSACTION_ID` VARCHAR — Wallet payment id of the order (transactions.wallet_txn_id); joins fact_dining_orders and fact_dining_transactions. Empty when the payment failed or is pending.
- `BRANCH_ID` INT — Club branch of the payment (dim_branches.branch_sk).
- `TRANSACTION_TYPE_ID` INT — Not the payment type: 1 = line of an order that was not cancelled, 2 = line of a cancelled order (dining_stage_id 6), reusing the purchase / refund codes of dim_transactions_types.type_sk. A cancelled order has no type 1 line, so never subtract type 2 from type 1.
- `TRANSACTION_STATUS_ID` INT — Status of the order's payment: 1 success, 2 failed, 3 pending (dim_transactions_status.status_sk). Keep 1: lines of delivered orders whose payment failed or is pending are included.
- `PAYMENT_METHOD_ID` INT — How the order was paid (dim_payments_method.payment_method_sk): 1 wallet, rarely 2 visa (card). Empty when paid another way (Apple Pay).
- `PAYMENT_MEDIUM_ID` INT — Channel of the payment (dim_payments_medium.payment_medium_sk): 1 = app.
- `MODULE_ID` INT — Service area of the payment (dim_modules.module_sk). Always 1 = dining here.
- `MEMBER_ID` VARCHAR — Member who placed and paid for the order (dim_members.member_sk).
- `DELIVERY_METHOD_ID` INT — How the member chose to receive the order: 1 pickup, 2 delivery (dim_delivery_method.delivery_method_sk).
- `DINING_STAGE_ID` INT — Order progress (dim_dining_stages.dining_stage_sk): 1 in_preparation, 2 ready_for_pickup, 3 delivery_accepted, 4 delivery_picked_up, 5 delivered, 6 cancelled. Empty for orders still pending (placed, not yet accepted by the restaurant).
- `RESTAURANT_ID` VARCHAR — Restaurant the order was placed at (dim_restaurants.restaurant_sk). Empty when the restaurant is not in dim_restaurants: test restaurants and outlets switched off before they were loaded.
- `WAITER_ID` VARCHAR — Waiter who accepted the delivery (dim_waiters.waiter_sk). Empty for pickup orders and deliveries no waiter accepted.
- `CATEGORY_ID` VARCHAR — Menu category the product was ordered from (dim_categories.category_sk). A product can be listed in several categories; a few lines point to another restaurant's category.
- `PRODUCT_ID` VARCHAR — Product ordered (dim_products.product_sk). Empty only on the single row of an order that has no lines.
- `TOTAL_PRICE` NUMBER — Line amount at order time: (product price, or its promotional price, plus picked options) x quantity, before tax, discount, delivery fee and tips. Summable; the only reliable historical selling price.
- `QUANTITY` INT — Units of the product on the line. Summable (Product Total Quantity).
- `TRANSACTION_CREATED_AT` INT — Day the order's payment was made (YYYYMMDD; dim_date.date_key).
- `CREATED_AT` TIMESTAMP_TZ — When the order was placed (with time zone).
- `UPDATED_AT` TIMESTAMP_TZ — When the order last changed, usually its latest stage change (with time zone).

### FACT_DINING_TRANSACTIONS — 21,868 rows

One row per payment attempt or refund at a club restaurant, for example a member paying a burger counter from the wallet in the app, a wallet badge tap at a cafe counter, or a card payment on the restaurant's card terminal. Built as the union of card payments from Paymob Accept (paymob_accept_visa_transactions, kept only for terminals mapped to a restaurant) and wallet purchases and refunds from Paymob Sync (sync_transactions, kept only for restaurant merchants, excluding Settlement). The terminal-to-restaurant and merchant-name mappings are set per club in dbt and include date-bounded terminal reassignments. This is the revenue source of truth for dining: keep transaction_status_id = 1 (failed and pending attempts are included), take purchases as transaction_type_id 1 and refunds as 2, and compute net revenue as purchases minus refunds, since refund amounts are positive. Group by the merchant text, not dim_restaurants; merchant is empty for card terminals not mapped on that date, which Net Purchased Revenue (merchant not empty) drops. Only source_id 3 (app) payments have an order in fact_dining_orders (join on transaction_id), and a few wallet payments appear on two rows, so count with COUNT(DISTINCT transaction_id). Build: incremental merge on id; card rows are added from the latest loaded payment time on, and wallet rows of the last 3 days are reprocessed so the app / counter split catches up with late app data.

- `ID` VARCHAR — Row key: hash of the provider's payment id. Meant to be unique, but a few wallet payments appear on two rows.
- `TRANSACTION_ID` VARCHAR — Provider payment id: the Paymob Accept transaction id on card rows, the Paymob Sync id on wallet rows (equal to transactions.wallet_txn_id and to fact_dining_orders.transaction_id for app orders).
- `SOURCE_ID` INT — Payment source (dim_payments_method.payment_method_sk): 2 visa = card on the restaurant's Paymob terminal, 3 app = wallet payment for an order placed in the member app, 4 counter = wallet payment taken at the counter with no app order.
- `TO_BADGE` VARCHAR — Wallet badge the money went to: the restaurant's merchant wallet on purchases, the member's wallet on refunds. Empty on card rows.
- `FROM_BADGE` VARCHAR — Wallet badge the money left: the member's wallet on purchases, the merchant's wallet on refunds. Empty on card rows.
- `MEMBER_ID` VARCHAR — Member who paid or was refunded, found from whichever badge is a member wallet (dim_members.member_sk). Empty on card rows and when the badge matches no member, so member-level spend covers wallet payments only.
- `TRANSACTION_TYPE_ID` INT — 1 purchase, 2 refund (dim_transactions_types.type_sk). On card rows taken from Paymob's refund flag.
- `TRANSACTION_STATUS_ID` INT — 1 success, 2 failed, 3 pending (dim_transactions_status.status_sk). Only 1 moved money. Status is kept as first loaded, so pending rows stay pending.
- `MERCHANT` VARCHAR — Restaurant the payment belongs to, as a name: card rows by terminal id and date, wallet rows by the Paymob Sync merchant name, both mapped per club in dbt. Empty for card terminals with no mapping on that date; no key to dim_restaurants, whose names differ.
- `AMOUNT` FLOAT — Amount in EGP. Refunds are positive (card refund signs are normalised), so net revenue = purchases - refunds on status 1 rows. Summable within one type; a handful of card purchases are negative.
- `TRANSACTION_CREATED_AT` INT — Day of the payment or refund (YYYYMMDD; dim_date.date_key). The date the dining revenue dashboards use.
- `CREATED_AT` TIMESTAMP_TZ — When the payment or refund was made, as reported by Paymob.

### FACT_DINING_VARIANTS_OPTIONS — 7,055 rows

One row per option a member picked on an ordered product, for example Large and Oat milk on a Latte, plus one row with empty option columns for every order line without options and for every dining payment that has no order behind it. Built from every dining payment in the app's transactions (purchases and refunds), linked to the order directly for purchases and through dining_orders_cancellations for refunds, then to the order lines and the picked options (dining_orders_options). For modifier analysis keep variant_option_id IS NOT NULL, transaction_type_id = 1, transaction_status_id = 1 and dining_stage_id <> 6. Unlike fact_dining_orders_products, a cancelled order appears here twice: its purchase as type 1 (stage 6) and its refund as type 2 (empty stage and delivery method). variant_price is the option price for one unit and the table has no quantity, so SUM(variant_price) is not option revenue; the line amount in fact_dining_orders_products.total_price already includes options. Build: incremental merge on id that adds rows for dining payments created since the last run and never revisits older rows, so a stage or payment status that changed later is not updated here.

- `ID` VARCHAR — Row key: hash of the app payment id, the order line id and the picked-option row id.
- `TRANSACTION_ID` VARCHAR — Wallet payment id (transactions.wallet_txn_id): the order's purchase on type 1 rows, the refund on type 2 rows. Empty when the payment failed or is pending.
- `BRANCH_ID` INT — Club branch of the payment (dim_branches.branch_sk).
- `TRANSACTION_TYPE_ID` INT — Payment type (dim_transactions_types.type_sk): 1 purchase, 2 refund of a cancelled order back to the member's wallet.
- `TRANSACTION_STATUS_ID` INT — Status of the payment as first loaded: 1 success, 2 failed, 3 pending (dim_transactions_status.status_sk). Keep 1.
- `PAYMENT_METHOD_ID` INT — How the payment was made (dim_payments_method.payment_method_sk): 1 wallet, rarely 2 visa (card). Empty when paid another way (Apple Pay).
- `PAYMENT_MEDIUM_ID` INT — Where the payment was made (dim_payments_medium.payment_medium_sk): 1 app; 4 admin_panel on refunds issued by staff.
- `MODULE_ID` INT — Service area of the payment (dim_modules.module_sk). Always 1 = dining here.
- `MEMBER_ID` VARCHAR — Member who placed the order (dim_members.member_sk). Empty on payments with no order behind them.
- `DELIVERY_METHOD_ID` INT — How the member chose to receive the order: 1 pickup, 2 delivery (dim_delivery_method.delivery_method_sk). Empty on refund rows and on payments with no order.
- `DINING_STAGE_ID` INT — Order stage when the row was first loaded (dim_dining_stages.dining_stage_sk): 1 in_preparation, 2 ready_for_pickup, 3 delivery_accepted, 4 delivery_picked_up, 5 delivered, 6 cancelled. Empty on refund rows, pending orders and payments with no order.
- `RESTAURANT_ID` VARCHAR — Restaurant of the order (dim_restaurants.restaurant_sk). Empty for restaurants not in dim_restaurants (test or switched off before loading) and for payments with no order.
- `WAITER_ID` VARCHAR — Waiter who accepted the delivery (dim_waiters.waiter_sk). Empty for pickup orders and deliveries no waiter accepted.
- `CATEGORY_ID` VARCHAR — Menu category the product was ordered from (dim_categories.category_sk). Empty on payments with no order.
- `PRODUCT_ID` VARCHAR — Product the option was picked on (dim_products.product_sk). Empty on payments with no order.
- `VARIANT_ID` VARCHAR — Choice group of the picked option, e.g. Size or Add on (dim_variants.variant_sk). Empty when no option was picked on the line.
- `VARIANT_OPTION_ID` VARCHAR — Option picked (dim_variants_options.option_sk). Empty on rows for lines without options and for payments with no order; filter it not empty to count picks.
- `VARIANT_PRICE` NUMBER — Price of the picked option for one unit at order time, already included in the line's total_price. Can be 0 or negative (e.g. a 'without' option); not multiplied by quantity, so not a revenue figure.
- `TRANSACTION_CREATED_AT` INT — Day of the payment, purchase or refund (YYYYMMDD; dim_date.date_key).
- `CREATED_AT` TIMESTAMP_TZ — When the payment (purchase or refund) was made.

### DIM_CATEGORIES — 112 rows

One row per menu category on one restaurant's menu, for example Burgers or Hot Drinks. Built from the app's dining_categories. The dining line facts join on category_id = category_sk. restaurant_id here is the app restaurant id, so join dim_restaurants.restaurant_id (not restaurant_sk); categories of test restaurants have no match there. The same category name exists on several menus, and hidden or deleted categories stay. Build: incremental merge on category_sk that picks up new and changed categories each run.

- `CATEGORY_SK` VARCHAR — Category key: hash of the app category id. The dining facts' category_id points here.
- `CATEGORY_ID` VARCHAR — Category id in the app (dining_categories.id).
- `RESTAURANT_ID` VARCHAR — Restaurant whose menu the category belongs to, as the app restaurant id (dim_restaurants.restaurant_id, not restaurant_sk).
- `NAME` VARCHAR — Category name shown on the menu, e.g. Burgers or Hot Drinks.
- `IS_ACTIVE` BOOLEAN — True when the category is shown on the menu; false = hidden by staff.
- `CREATED_AT` TIMESTAMP_TZ — When the category was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the category was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the category was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_PRODUCTS — 743 rows

One row per menu item in the member app's dining menus, for example a Cheeseburger or a Latte (app products, not Odoo). Built from the app's dining_products. Dining order facts join on product_id = product_sk; Odoo facts use dim_odoo_products. A product has no restaurant column: take the restaurant from the order line, or through dim_categories. price is today's menu price, not what was paid: use fact_dining_orders_products.total_price for sales and product_price_evolution for price history. Hidden (is_active false), unavailable and soft-deleted products stay because facts still point to them. Build: incremental merge on product_sk that picks up new and changed products each run.

- `PRODUCT_SK` VARCHAR — Product key: hash of the app product id. The dining facts' product_id points here.
- `PRODUCT_ID` VARCHAR — Product id in the app (dining_products.id).
- `NAME` VARCHAR — Product name shown on the menu. Not unique: different restaurants can sell products with the same name.
- `PRICE` NUMBER — Current regular menu price of one unit, before options. Can be 0. Not the price paid on past orders.
- `DISCOUNTED_PRICE` NUMBER — Promotional price; when filled, members pay this instead of price (even when it is 0). Rarely used.
- `IS_AVAILABLE` BOOLEAN — False when the product is temporarily unavailable; such products are dropped from the basket at checkout.
- `IS_UPSELL` BOOLEAN — Not used today: always false. Meant to mark products suggested as extras (meaning not confirmed).
- `IS_ACTIVE` BOOLEAN — True when the product is shown on the menu; false = hidden by staff and cannot be ordered.
- `CREATED_AT` TIMESTAMP_TZ — When the product was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the product was last changed in the app (e.g. price or availability). Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the product was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_RESTAURANTS — 7 rows

One row per dining outlet that members can order from in the member app, for example a burger counter or the pool bar. Built from the app's restaurant list (staging dining_restaurants). The order facts join here on restaurant_id = restaurant_sk. Only restaurants that were live (active, not testing, not deleted) when they were loaded are kept, so orders at test restaurants, and at an outlet that was already switched off, have an empty restaurant_id in the order facts. For the same reason is_active and is_testing do not show later changes: a restaurant switched off after it was loaded keeps its last loaded values. Payments in fact_dining_transactions carry a merchant name instead and have no key to this table. Build: incremental merge on restaurant_sk that takes new or changed restaurants each run, but only those that are active, not testing and not deleted at that moment (a full refresh would skip this filter and load test and inactive restaurants too).

- `RESTAURANT_SK` VARCHAR — Restaurant key: hash of the app restaurant id. The order facts' restaurant_id points here.
- `RESTAURANT_ID` VARCHAR — Restaurant id in the app (dining_restaurants.id). dim_categories.restaurant_id and product_price_evolution.restaurant_id hold this id, not restaurant_sk.
- `ODOO_ID` VARCHAR — Meant to hold the restaurant's id in Odoo ERP. Not filled today: always 0.
- `NAME` VARCHAR — Restaurant name shown in the app. Spelled differently from fact_dining_transactions.merchant, so it cannot be matched to it by name.
- `MERCHANT_USERNAME` VARCHAR — Restaurant's merchant account at the wallet provider (Paymob Sync); wallet purchases and refunds for its orders are booked against it. Several restaurants can share one merchant.
- `AVG_RATINGS` NUMBER — Average member star rating (1-5) kept by the app; 0 = no ratings yet. Which star rating it averages is not confirmed. Value as of the last load.
- `NO_OF_RATINGS` INT — Number of member ratings behind avg_ratings, as of the last load.
- `LOCATION` VARCHAR — Free-text place of the restaurant in the club, e.g. Club House. Mostly empty and spelled inconsistently.
- `AVAILABILITY` VARCHAR — Ordering status set by staff at the last load: open (taking orders), busy or closed (new orders refused). A snapshot, not history.
- `DELIVERY_METHOD` VARCHAR — How members can receive orders: pickup (collect at the counter) or both (pickup or delivery to a club zone). The app also allows delivery only.
- `NORMAL_DELIVERY_MINS` INT — Estimated order time in minutes shown to members under normal load.
- `BUSY_DELIVERY_MINS` INT — Estimated order time in minutes shown to members when the restaurant is busy.
- `TAX_TYPE` VARCHAR — How tax is added to orders: percentage (tax_value % of the order subtotal) or fixed (tax_value as a flat amount per order).
- `TAX_VALUE` NUMBER — Tax rate or amount used with tax_type. 0 = no tax added to orders.
- `IS_ACTIVE` BOOLEAN — Always true here: only active restaurants are loaded, and a restaurant switched off later is not updated. Check the app or staging for the current state.
- `IS_TESTING` BOOLEAN — Always false here: test restaurants are not loaded, so their orders have an empty restaurant_id in the order facts.
- `CREATED_AT` TIMESTAMP_TZ — When the restaurant was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the restaurant was last changed in the app (e.g. availability or settings), as of the last load.
- `DELETED_AT` TIMESTAMP_TZ — Not filled today: deleted restaurants are not loaded, and the app retires outlets by switching them off rather than deleting them.

### DIM_VARIANTS — 276 rows

One row per choice group offered on menu products, for example Size, Flavor or Add on. Built from the app's dining_variants. fact_dining_variants_options.variant_id joins variant_sk, while dim_variants_options.variant_id holds the app id and joins variant_id. Each product has its own groups, so the same title (such as Size) appears many times; group by title to compare across menus. Inactive and deleted groups stay. Build: incremental merge on variant_sk that picks up new and changed groups each run.

- `VARIANT_SK` VARCHAR — Choice group key: hash of the app group id. fact_dining_variants_options.variant_id points here.
- `VARIANT_ID` VARCHAR — Choice group id in the app (dining_variants.id). dim_variants_options.variant_id holds this id.
- `TITLE` VARCHAR — Group name shown to the member, e.g. Size, Flavor or Add on.
- `MIN_CHOICES` INT — Least number of options the member must pick from the group; 0 = optional. A negative value is a data error.
- `MAX_CHOICES` INT — Most options the member may pick from the group.
- `IS_ACTIVE` BOOLEAN — False when the group is switched off and not offered.
- `CREATED_AT` TIMESTAMP_TZ — When the group was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the group was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the group was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_VARIANTS_OPTIONS — 953 rows

One row per option inside a choice group, for example Large in Size or Extra cheese in Add on, with the price it currently adds to the product. Built from the app's dining_variants_options. fact_dining_variants_options.variant_option_id joins option_sk. variant_id here is the app id of the group, so join dim_variants.variant_id (not variant_sk). price is today's catalogue price; the price paid on an order is fact_dining_variants_options.variant_price. Inactive and deleted options stay. Build: incremental merge on option_sk that picks up new and changed options each run.

- `OPTION_SK` VARCHAR — Option key: hash of the app option id. fact_dining_variants_options.variant_option_id points here.
- `OPTION_ID` VARCHAR — Option id in the app (dining_variants_options.id).
- `VARIANT_ID` VARCHAR — Choice group the option belongs to, as the app group id (dim_variants.variant_id, not variant_sk).
- `NAME` VARCHAR — Option name shown to the member, e.g. Large or Extra cheese. Empty on a few options.
- `PRICE` NUMBER — Current amount added to the product's unit price when picked. 0 = free choice; a negative value lowers the price (e.g. a 'without' option).
- `DISCOUNTED_PRICE` NUMBER — Promotional option price that replaces price when filled. Almost never used.
- `IS_ACTIVE` BOOLEAN — False when the option is switched off and not offered.
- `CREATED_AT` TIMESTAMP_TZ — When the option was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the option was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the option was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_WAITERS — 0 rows

One row per waiter who delivers dining orders to members inside the club, using the separate waiter app to accept, pick up and deliver orders. Built from the app's waiter list (staging dining_waiters); name and phone are left out on purpose. fact_dining_orders.waiter_id joins waiter_sk, and only delivery orders that a waiter accepted have one. Waiters are not tied to a restaurant, and employee_id is not filled, so there is no link to HR employees. Former waiters stay, usually with has_app_access = false. Build: incremental merge on waiter_sk that picks up new and changed waiters each run; deleted waiters stay with deleted_at filled.

- `WAITER_SK` VARCHAR — Waiter key: hash of the app waiter id. The dining facts' waiter_id points here.
- `WAITER_ID` VARCHAR — Waiter id in the app (dining_waiters.id).
- `EMPLOYEE_ID` VARCHAR — Not filled today. Meant for the waiter's staff number, shown to members when they rate a delivery.
- `HAS_APP_ACCESS` BOOLEAN — True when the waiter may sign in to the waiter app; false blocks sign-in (typically former staff).
- `IS_AVAILABLE` BOOLEAN — True when the waiter was available to take delivery orders at the last load. A snapshot, not history.
- `CREATED_AT` TIMESTAMP_TZ — When the waiter was added in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the waiter was last changed in the app (e.g. availability). Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the waiter was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### PRODUCT_PRICE_EVOLUTION — 999 rows

One row per price version of an app menu product: the first price captured, then one row each time the price changed, for example a Latte at 60 (version 1) and later at 65 (version 2). Built from the product_price_scd snapshot, a daily dbt snapshot of dining_products prices with the product's first menu category and its restaurant. Filter is_current_version for today's price (Latest Price, Products with Price Changes). Identify a product by product_id: restaurant_id plus product_name is not unique, so products sharing a name are merged when counted by name. base_price is the first price the snapshot saw, not necessarily the launch price, and effective_from / effective_to are daily snapshot run times; a product deleted in the app has its last version closed and no current version. Build: rebuilt in full as a table every run, in its own task after the daily price snapshot; a post-hook re-adds the (product_id, version_num) primary key on Snowflake after each rebuild.

- `RESTAURANT_ID` VARCHAR — Restaurant whose menu lists the product, as the app restaurant id (dim_restaurants.restaurant_id, not restaurant_sk); includes test restaurants. Empty when the product sits in no live category.
- `RESTAURANT_NAME` VARCHAR — Restaurant name as it was when this version was captured.
- `CATEGORY_NAME` VARCHAR — Menu category name when this version was captured (the first category when the product is in several).
- `PRODUCT_NAME` VARCHAR — Product name when this version was captured. Not unique: use product_id to tell products apart.
- `PRICE` NUMBER — Menu price of one unit in this version.
- `VERSION_NUM` INT — Version number per product in time order: 1 = first captured price.
- `BASE_PRICE` NUMBER — Product's first captured price (its version 1).
- `CHANGE_FROM_BASE` NUMBER — price - base_price, rounded to 2 decimals. 0 on version 1.
- `PERCENT_CHANGE_FROM_BASE` NUMBER — Change from base_price in percent, rounded to 2 decimals. Empty when base_price is 0.
- `CHANGE_FROM_PREVIOUS` NUMBER — price - previous version's price. Empty on version 1.
- `PERCENT_CHANGE_FROM_PREVIOUS` NUMBER — Change from the previous version in percent. Empty on version 1 or when the previous price was 0.
- `CHANGE_DIRECTION` VARCHAR — Initial Price (version 1), Increase or Decrease versus the previous version. No Change is possible but does not normally occur, because a version is only created when the price changes.
- `EFFECTIVE_FROM` TIMESTAMP — When the snapshot first saw this price (daily snapshot run time, no time zone), not the exact time of the edit.
- `EFFECTIVE_TO` TIMESTAMP — When the snapshot saw the next price or saw the product deleted. Empty for the current version.
- `IS_CURRENT_VERSION` BOOLEAN — True for the price in effect now (effective_to empty). A deleted product has no current version.

### PRODUCT_PRICE_SCD — 999 rows

dbt snapshot (SCD type 2) of dining product prices. One row per product price version; DBT_VALID_FROM / DBT_VALID_TO bound each version, DBT_VALID_TO is NULL for the current one. Prefer PRODUCT_PRICE_EVOLUTION, which is built from it.

- `ID` VARCHAR
- `NAME` VARCHAR
- `PRICE` NUMBER
- `IS_ACTIVE` BOOLEAN
- `CATEGORY_ID` VARCHAR
- `CATEGORY_NAME` VARCHAR
- `RESTAURANT_ID` VARCHAR
- `RESTAURANT_NAME` VARCHAR
- `CREATED_AT` TIMESTAMP_TZ
- `UPDATED_AT` TIMESTAMP_TZ
- `DBT_SCD_ID` VARCHAR
- `DBT_UPDATED_AT` TIMESTAMP
- `DBT_VALID_FROM` TIMESTAMP
- `DBT_VALID_TO` TIMESTAMP
<!-- CATALOG:END -->
