# Procurement

Odoo purchasing: purchase requests, their approval, RFQs, purchase orders, order lines and receiving. No dashboard reads this domain yet, so nothing here is a verified metric: state the definition used with every answer.

The flow is purchase request (PR) → approval → draft RFQ → purchase order (PO) → receipt (stock picking).

## Which table answers what

| Question | Table | Grain |
|---|---|---|
| PO spend, vendors, PO status, approval and receiving lead time | `FACT_PURCHASE_ORDERS` | one purchase order |
| What was bought: product, category, quantity, price, quantity received | `FACT_PURCHASE_ORDER_LINES` | one PO line |
| Requests raised, by department and status | `FACT_PURCHASE_REQUESTS` | one purchase request |
| Requested items and how much has been bought against them | `FACT_PURCHASE_REQUEST_LINES` | one request line |
| Which PO line fulfils which request line | `FACT_PURCHASE_REQUEST_ALLOCATIONS` | one allocation |
| How long each approval step took | `FACT_REQUEST_APPROVAL` | one purchase request |
| End-to-end timeline of a PO: request, RFQ, approvals, receipt | `FACT_PURCHASE_ORDER_REQUEST_LIFECYCLE` | one purchase order |

## Join map

Parent-child links use the natural Odoo ids, not surrogate keys:

```
FACT_PURCHASE_ORDER_LINES.ORDER_ID            = FACT_PURCHASE_ORDERS.PURCHASE_ORDER_ID
FACT_PURCHASE_REQUEST_LINES.REQUEST_ID        = FACT_PURCHASE_REQUESTS.PURCHASE_REQUEST_ID
FACT_REQUEST_APPROVAL.REQUEST_ID              = FACT_PURCHASE_REQUESTS.PURCHASE_REQUEST_ID
FACT_PURCHASE_REQUEST_ALLOCATIONS.PURCHASE_REQUEST_LINE_ID = FACT_PURCHASE_REQUEST_LINES.PURCHASE_REQUEST_LINE_ID
FACT_PURCHASE_REQUEST_ALLOCATIONS.PURCHASE_LINE_ID         = FACT_PURCHASE_ORDER_LINES.PURCHASE_ORDER_LINE_ID
FACT_PURCHASE_ORDER_REQUEST_LIFECYCLE.PURCHASE_ORDER_ID    = FACT_PURCHASE_ORDERS.PURCHASE_ORDER_ID
FACT_PURCHASE_ORDER_REQUEST_LIFECYCLE.PURCHASE_REQUEST_ID  = FACT_PURCHASE_REQUESTS.PURCHASE_REQUEST_ID
```

Dimensions join on surrogate keys as usual:

```
.PARTNER_ID (vendor) -> DIM_PARTNERS.PARTNER_SK        .PRODUCT_ID  -> DIM_ODOO_PRODUCTS.PRODUCT_SK
.CATEGORY_ID         -> DIM_ODOO_CATEGORIES.CATEGORY_SK .DEPARTMENT_ID -> DIM_DEPARTMENTS.DEPARTMENT_SK
.USER_ID (buyer)     -> DIM_USERS.USER_SK               .CURRENCY_ID -> DIM_CURRENCIES.CURRENCY_SK
.ORDER_STATE_ID      -> DIM_ORDER_STATES   (1 accounting_approve, 2 draft, 3 cancel, 4 done, 5 final_approve, 6 purchase, 7 sent)
.INVOICE_STATE_ID    -> DIM_INVOICE_STATES (1 to invoice, 2 no, 3 invoiced)
.REQUEST_STATE_ID    -> DIM_REQUEST_STATES (1 approved, 2 draft, 3 rejected, 4 done, 5 to_approve, 6 accounting_approve)
.PURCHASE_STATE_ID   -> DIM_PURCHASE_STATES (1 purchase, 2 draft, 3 cancel, 4 done)
.DATE_ORDER, .DATE_APPROVE, .DATE_DONE, .CREATED_AT -> DIM_DATE.DATE_KEY
```

## Working rules

- **Committed spend** = `SUM(AMOUNT_TOTAL)` on POs in a confirmed state, `ORDER_STATE_ID IN (6, 4)` (purchase, done), dated by `DATE_ORDER`. Draft, sent, approval-stage and cancelled POs are pipeline, not spend.
- **Lead times are precomputed** on `FACT_PURCHASE_ORDERS`: `APPROVAL_TIME_DAYS` (creation → approval) and `RECIEVE_TIME_DAYS` (approval → receipt; the column name carries that spelling). Request approval steps are in minutes on `FACT_REQUEST_APPROVAL` (`DRAFT_TO_TO_APPROVE_MINS`, `TO_APPROVE_TO_APPROVED_MINS`, `APPROVED_TO_DONE_MINS`, `TOTAL_DURATION_MINS`).
- **Received versus ordered** on a line: `QTY_RECEIVED / NULLIF(PRODUCT_QTY, 0)`.
- **Line value** is `PRICE_SUBTOTAL` (excluding tax); the PO header's `AMOUNT_TOTAL` includes tax. The two do not add up to each other.
- **`FACT_PURCHASE_ORDERS.PRODUCT_ID`** holds a single product per PO header; analyse products on the lines.

## Reference queries

Committed spend by month and vendor:

```sql
SELECT d.YEAR, d.MONTH, v.NAME AS vendor,
       COUNT(*)              AS purchase_orders,
       SUM(po.AMOUNT_TOTAL)  AS committed_spend
FROM DATA_WAREHOUSE.FACT_PURCHASE_ORDERS po
JOIN DATA_WAREHOUSE.DIM_DATE d          ON d.DATE_KEY = po.DATE_ORDER
LEFT JOIN DATA_WAREHOUSE.DIM_PARTNERS v ON v.PARTNER_SK = po.PARTNER_ID
WHERE po.ORDER_STATE_ID IN (6, 4)
  AND po.DATE_ORDER BETWEEN 20260101 AND 20261231
GROUP BY d.YEAR, d.MONTH, v.NAME
ORDER BY d.YEAR, d.MONTH, committed_spend DESC;
```

Spend by product category (lines of confirmed POs):

```sql
SELECT c.NAME AS category,
       SUM(pl.PRICE_SUBTOTAL) AS spend_excl_tax,
       SUM(pl.PRODUCT_QTY)    AS qty_ordered,
       SUM(pl.QTY_RECEIVED)   AS qty_received
FROM DATA_WAREHOUSE.FACT_PURCHASE_ORDER_LINES pl
LEFT JOIN DATA_WAREHOUSE.DIM_ODOO_CATEGORIES c ON c.CATEGORY_SK = pl.CATEGORY_ID
WHERE pl.ORDER_STATE_ID IN (6, 4)
  AND pl.DATE_ORDER BETWEEN 20260101 AND 20261231
GROUP BY c.NAME
ORDER BY spend_excl_tax DESC;
```

Purchase-request approval time by department:

```sql
SELECT dp.DEPARTMENT_NAME,
       COUNT(*)                              AS requests,
       AVG(ra.TOTAL_DURATION_MINS) / 60.0    AS avg_hours_draft_to_done,
       AVG(ra.TO_APPROVE_TO_APPROVED_MINS) / 60.0 AS avg_hours_waiting_approval
FROM DATA_WAREHOUSE.FACT_PURCHASE_REQUESTS pr
LEFT JOIN DATA_WAREHOUSE.FACT_REQUEST_APPROVAL ra ON ra.REQUEST_ID = pr.PURCHASE_REQUEST_ID
LEFT JOIN DATA_WAREHOUSE.DIM_DEPARTMENTS dp       ON dp.DEPARTMENT_SK = pr.DEPARTMENT_ID
WHERE pr.CREATED_AT BETWEEN 20260101 AND 20261231
GROUP BY dp.DEPARTMENT_NAME
ORDER BY requests DESC;
```

<!-- CATALOG:START (generated by scripts/build.py from the dbt yml; edit the yml, not this block) -->
## Table catalog

Schema `DATA_WAREHOUSE`. Row counts are a OWEST_PRODUCTION snapshot (2026-10-11): use them to spot empty tables, not as facts. `[PII]` marks personal data.

### FACT_PURCHASE_ORDERS — 362 rows

One row per purchase order (PO) sent to a supplier in Odoo, in every status from draft quotation to cancelled, for example P03554 with its vendor, total, confirmation date and receipt date. Built from the staging copy of Odoo `purchase.order`, with the receipt date taken from staging stock_picking (transfers whose origin is the PO reference) and the offer date from draft_rfq. For committed spend filter order_state_id IN (6, 4) (purchase, done) and date by date_order; draft, sent, approval-stage and cancelled POs are pipeline, not spend. amount_total includes tax, is rounded to a whole number and is in the order's currency: a few POs are in USD or EUR and no warehouse table carries the currency, so a plain SUM mixes currencies. Analyse products on fact_purchase_order_lines (order_id = purchase_order_id); product_id here is only the first line's product. When a PO has several receipts, date_done and recieve_time_days come from one of them picked arbitrarily; use fact_purchase_order_request_lifecycle.picking_date_done for the latest receipt. Build: incremental merge on the PO, re-reading POs changed in Odoo since the last run (insert_date).

- `ID` VARCHAR — Warehouse key of the purchase order (hash of the Odoo PO id). One row per PO.
- `PURCHASE_ORDER_ID` INT — Odoo id of the purchase order. PO lines (order_id) and the lifecycle table (purchase_order_id) join here.
- `ORDER_CODE` VARCHAR — PO reference, e.g. P03554. Receipts in stock_picking carry it in their origin.
- `PARTNER_ID` VARCHAR — Supplier the order is placed with (dim_partners.partner_sk).
- `USER_ID` VARCHAR — Buyer: purchasing user responsible for the order (dim_users.user_sk). Empty when no buyer is set or the user is archived in Odoo (archived users are not loaded).
- `PRODUCT_ID` VARCHAR — Product of the PO's first line only (dim_odoo_products.product_sk). Use fact_purchase_order_lines for every product on the order. Empty when that line has no product.
- `ORDER_STATE_ID` INT — Current PO status (dim_order_states.order_state_sk): 2 draft (request for quotation), 7 sent (quotation e-mailed to the vendor; rarely used), 1 accounting_approve and 5 final_approve (club approval steps), 6 purchase (confirmed order), 4 done (locked), 3 cancel. Committed spend = 6 or 4.
- `INVOICE_STATE_ID` INT — Billing status of the PO (dim_invoice_states.invoice_state_sk): 2 no (nothing to bill yet), 1 to invoice (vendor bill expected), 3 invoiced (fully billed).
- `DATE_APPROVE` INT — Day the PO was confirmed, i.e. moved to purchase after its approval steps (YYYYMMDD; dim_date.date_key). Empty if never confirmed; stays filled on a confirmed PO that was later cancelled or reset.
- `DATE_ORDER` INT — Order date of the PO, set on the quotation as its order deadline (YYYYMMDD; dim_date.date_key). The date to use for committed spend; the confirmation day is date_approve.
- `DATE_DONE` INT — Day goods were received: the validation day of one of the PO's receipts (YYYYMMDD; dim_date.date_key). With several receipts (partial deliveries) the one used is arbitrary, and Odoo also stamps a cancelled transfer. Empty when that receipt is still pending or none exists.
- `RFQ_DATE_REQUEST` INT — Day the supplier offer (draft RFQ) this PO was made from was requested or registered (YYYYMMDD; dim_date.date_key; meaning not confirmed). Empty for POs not made from an offer.
- `APPROVAL_TIME_DAYS` FLOAT — Whole calendar days from PO creation to confirmation (created_at to date_approve), covering all approval steps. Empty if never confirmed. Average it; do not sum.
- `RECIEVE_TIME_DAYS` FLOAT — Whole calendar days from PO confirmation (date_approve) to receipt (date_done); spelling kept from the original model. Empty when not confirmed or not received; can be negative when goods were received before the final confirmation date. Inherits the arbitrary receipt choice of date_done. Average it; do not sum.
- `AMOUNT_TOTAL` FLOAT — PO total including tax, in the order's currency (mostly local currency; a few POs are in USD or EUR), rounded to a whole number on load. Summable as committed spend over POs with order_state_id 6 or 4, once per PO; not equal to the sum of line price_subtotal, which excludes tax.
- `CREATED_BY` VARCHAR — Odoo user who created the PO (dim_users.user_sk). Empty when that user is not in dim_users (archived users are not loaded).
- `UPDATED_BY` VARCHAR — Odoo user who last changed the PO (dim_users.user_sk). Often empty: the last change is frequently made by a user that is not in dim_users, such as Odoo's archived system user that runs automatic jobs.
- `CREATED_AT` INT — Day the PO was created in Odoo (YYYYMMDD; dim_date.date_key).
- `INSERT_DATE` TIMESTAMP_TZ — When the PO was last changed in Odoo (Odoo write_date, Cairo time). Despite the name it is not our load time; the incremental load re-reads POs changed after the latest value.

### FACT_PURCHASE_ORDER_LINES — 1,834 rows

One row per product line on a purchase order, for example a quantity of staff hoodies at a unit price on P03554, for POs in every status. Built from the staging copy of Odoo `purchase.order.line`, with the PO status and billing status copied from the parent PO and the category taken from the product. For spend filter order_state_id IN (6, 4) (purchase, done) and date by date_order; price_subtotal is the summable money (before tax, whole number), and the lines do not add up to the header amount_total, which includes tax. Amounts are in the order's currency: a few POs are in USD or EUR and the currency is not carried here (staging purchase_order_line.currency_id has it). Join order_id to fact_purchase_orders.purchase_order_id (the Odoo id, not the warehouse key); request lines link in through fact_purchase_request_allocations.purchase_line_id. Build: incremental merge on the line, re-reading lines whose line or parent PO changed in Odoo since the last run, so the copied PO status stays current.

- `ID` VARCHAR — Warehouse key of the PO line (hash of the Odoo line id). One row per line.
- `PURCHASE_ORDER_LINE_ID` INT — Odoo id of the PO line. fact_purchase_request_allocations.purchase_line_id joins here.
- `PARTNER_ID` VARCHAR — Supplier of the order, copied from the PO (dim_partners.partner_sk).
- `PRODUCT_ID` VARCHAR — Product ordered (dim_odoo_products.product_sk). Empty for lines without a product or whose product is archived in Odoo (archived products are not loaded).
- `CATEGORY_ID` VARCHAR — Product category of the line's product (dim_odoo_categories.category_sk), as the product is categorised at load time. Empty when the product is empty.
- `ORDER_ID` INT — Purchase order the line belongs to, as the Odoo PO id (fact_purchase_orders.purchase_order_id), not the warehouse key.
- `ORDER_STATE_ID` INT — Status of the parent PO (dim_order_states.order_state_sk), same codes as fact_purchase_orders.order_state_id: 2 draft, 7 sent, 1 accounting_approve, 5 final_approve, 6 purchase, 4 done, 3 cancel. Spend = 6 or 4.
- `INVOICE_STATE_ID` INT — Billing status of the parent PO (dim_invoice_states.invoice_state_sk): 2 no, 1 to invoice, 3 invoiced.
- `PRODUCT_QTY` FLOAT — Quantity ordered, in the line's purchase unit. Summable per product, not across different products.
- `PRICE_SUBTOTAL` FLOAT — Line amount before tax in the order's currency, rounded to a whole number on load; usually product_qty x price_unit. Safe to SUM for spend excluding tax on lines of confirmed POs (order_state_id 6 or 4).
- `PRICE_UNIT` FLOAT — Unit price before tax in the order's currency, with decimals. Not summable.
- `DISCOUNT` FLOAT — Discount percent on the line. Always 0: line discounts are not used.
- `QTY_RECEIVED` FLOAT — Quantity received so far against the line. Received vs ordered = qty_received / NULLIF(product_qty, 0); can exceed product_qty.
- `DATE_ORDER` INT — Order date of the parent PO (YYYYMMDD; dim_date.date_key). Use it to date line spend.
- `CREATED_BY` VARCHAR — Odoo user who created the line (dim_users.user_sk). Empty when that user is not in dim_users (archived users are not loaded).
- `UPDATED_BY` VARCHAR — Odoo user who last changed the line (dim_users.user_sk). Empty when that user is not in dim_users (archived users are not loaded).
- `CREATED_AT` INT — Day the line was created in Odoo (YYYYMMDD; dim_date.date_key).
- `INSERT_DATE` TIMESTAMP_TZ — When the line was last changed in Odoo (Odoo write_date, Cairo time). Not our load time; the incremental load re-reads lines changed after the latest value.

### FACT_PURCHASE_ORDER_REQUEST_LIFECYCLE — 362 rows

One row per purchase order, extended with the supplier offer (draft RFQ) it was made from, the purchase request behind that offer, the request's approval timestamps and the PO's latest goods receipt, for example P03554 made from an approved offer on PR02357. Built from staging purchase_order, draft_rfq, purchase_request and stock_picking (latest receipt per PO reference), plus fact_request_approval_history (table FACT_REQUEST_APPROVAL). Request-side columns are filled only for POs made from an offer, so measure request-to-PO lead times on that subset; join purchase_order_id to fact_purchase_orders and purchase_request_id to fact_purchase_requests.purchase_request_id. For spend use fact_purchase_orders (same amount_total and the same order_state_id IN (6, 4) filter). Request status, offer count and approval timestamps are copied when the PO last changed in Odoo and are not refreshed when only the request moves, so take current request status from fact_purchase_requests; the approval timestamps also inherit the gaps of FACT_REQUEST_APPROVAL. accounting_approve_at and gm_approve_at are not logged approvals but the PO confirmation time split at an amount of 50,000. Build: incremental merge on the PO, re-reading POs changed in Odoo since the last run (insert_date).

- `ID` VARCHAR — Warehouse key of the purchase order (hash of the Odoo PO id); same value as fact_purchase_orders.id. One row per PO.
- `PURCHASE_ORDER_ID` INT — Odoo id of the purchase order (fact_purchase_orders.purchase_order_id).
- `ORDER_CODE` VARCHAR — PO reference, e.g. P03554.
- `PARTNER_ID` VARCHAR — Supplier the order is placed with (dim_partners.partner_sk).
- `PRODUCT_ID` VARCHAR — Product of the PO's first line only (dim_odoo_products.product_sk). Use fact_purchase_order_lines for every product.
- `ORDER_STATE_ID` INT — Current PO status (dim_order_states.order_state_sk): 2 draft, 7 sent, 1 accounting_approve, 5 final_approve, 6 purchase (confirmed), 4 done, 3 cancel. Confirmed POs = 6 or 4.
- `DRAFT_RFQ_ID` INT — Odoo id of the supplier offer (draft RFQ) the PO was made from, as stored on the PO. Empty for POs created directly.
- `PO_DATE_ORDER` INT — Order date of the PO (YYYYMMDD; dim_date.date_key); same as fact_purchase_orders.date_order.
- `PO_DATE_APPROVE` INT — Day the PO was confirmed, moved to purchase (YYYYMMDD; dim_date.date_key). Empty if never confirmed.
- `PO_CREATED_AT` INT — Day the PO was created in Odoo (YYYYMMDD; dim_date.date_key).
- `DRAFT_RFQ_NATURAL_ID` INT — Odoo id of the same offer, read from the offer record; equals draft_rfq_id whenever the offer is loaded. Empty when the PO has no offer.
- `RFQ_STATE_ID` INT — Status of the offer (dim_draft_rfq_states.draft_rfq_state_sk): 1 approved (chosen and turned into this PO), 2 draft, 3 rejected. In practice 1 whenever filled.
- `PURCHASE_REQUEST_ID` INT — Purchase request the offer answers, as the Odoo request id (fact_purchase_requests.purchase_request_id). Empty for POs not made from an offer.
- `RFQ_DATE_REQUEST` INT — Day the offer was requested or registered (YYYYMMDD; dim_date.date_key; meaning not confirmed). Empty without an offer.
- `RFQ_CREATED_AT` INT — Day the offer was created in Odoo (YYYYMMDD; dim_date.date_key). Empty without an offer.
- `STOCK_PICKING_ID` INT — Odoo id of the PO's latest goods receipt: the stock transfer whose origin is the PO reference with the latest validation time (pending ones last). Empty when the PO has no receipt.
- `PICKING_DATE` INT — Day that receipt was created, usually the PO's own date (YYYYMMDD; dim_date.date_key).
- `PICKING_DATE_DONE` INT — Day the latest receipt was validated, i.e. goods received (YYYYMMDD; dim_date.date_key); Odoo also stamps a cancelled transfer. Empty while pending. More reliable than fact_purchase_orders.date_done for POs with several receipts.
- `CURRENCY_ID` VARCHAR — Currency of the linked purchase request (dim_currencies.currency_sk), not of the PO; amount_total is in the PO's own currency. Empty when no request is linked.
- `AMOUNT_TOTAL` FLOAT — PO total including tax, in the order's currency, rounded to a whole number on load; same as fact_purchase_orders.amount_total. Sum once per PO over confirmed POs only.
- `OFFER_COUNT` INT — Number of supplier offers collected for the linked request, as of the PO's last change. Empty when no request is linked.
- `REQUEST_STATE_ID` INT — Status of the linked request as of the PO's last change (dim_request_states.request_state_sk): 2 draft, 5 to_approve, 6 accounting_approve, 1 approved, 4 done, 3 rejected. Can lag the current status in fact_purchase_requests. Empty when no request is linked.
- `PR_CREATED_AT` INT — Day the linked request was raised (YYYYMMDD; dim_date.date_key). Empty when no request is linked.
- `DRAFT_AT` TIMESTAMP — First time the linked request was sent back to draft (Cairo time; from FACT_REQUEST_APPROVAL). Nearly always empty; not the request's start.
- `TO_APPROVE_AT` TIMESTAMP — First time the linked request was submitted for approval (Cairo time; from FACT_REQUEST_APPROVAL). Often missing, see that table.
- `APPROVED_AT` TIMESTAMP — First time the linked request was approved (Cairo time; from FACT_REQUEST_APPROVAL). Often missing, see that table.
- `DONE_AT` TIMESTAMP — First time the linked request was marked done (Cairo time; from FACT_REQUEST_APPROVAL).
- `REJECTED_AT` TIMESTAMP — First time the linked request was rejected (Cairo time; from FACT_REQUEST_APPROVAL). Rarely set, since rejected requests seldom lead to a PO.
- `ACCOUNTING_APPROVE_AT` TIMESTAMP — Proxy for accounting sign-off, not a logged event and not the request's accounting_approve step: the PO confirmation time (date_approve, Cairo time) when amount_total is below 50,000, otherwise empty. The threshold is applied in the order's currency.
- `GM_APPROVE_AT` TIMESTAMP — Proxy for General Manager sign-off, which Odoo does not timestamp: the PO confirmation time (date_approve, Cairo time) when amount_total is 50,000 or more, otherwise empty. The threshold is applied in the order's currency.
- `INSERT_DATE` TIMESTAMP_TZ — When the PO was last changed in Odoo (Odoo write_date, Cairo time). Not our load time; the incremental load re-reads POs changed after the latest value.

### FACT_PURCHASE_REQUESTS — 266 rows

One row per purchase request a department raises in Odoo before anything is bought, in every status, for example PR02357 asking for cleaning supplies. Built from the staging copy of Odoo `purchase.request`; product and category come from the request's first line only. Items are on fact_purchase_request_lines (request_id = purchase_request_id), approval timing on fact_request_approval_history (table FACT_REQUEST_APPROVAL), and the PO made from a supplier offer on fact_purchase_order_request_lifecycle. Count requests by request_state_id; drop 2 draft (not submitted) and 3 rejected when counting requests that went through. done means purchasing has handled the request, not that anything was bought: many items are served from stock. The table holds no amounts. Build: incremental merge on the request, re-reading requests changed in Odoo since the last run (insert_date).

- `ID` VARCHAR — Warehouse key of the purchase request (hash of the Odoo request id). One row per request.
- `PURCHASE_REQUEST_ID` INT — Odoo id of the purchase request. Request lines (request_id), the approval timeline (request_id) and the lifecycle table (purchase_request_id) join here.
- `DEPARTMENT_ID` VARCHAR — Department the request is for (dim_departments.department_sk). Empty when no department was set.
- `CATEGORY_ID` VARCHAR — Product category of the request's first-line product (dim_odoo_categories.category_sk); says nothing about the other items. Empty when that line has no product.
- `PRODUCT_ID` VARCHAR — Product of the request's first line only (dim_odoo_products.product_sk). Use fact_purchase_request_lines for every item. Empty when that line is free text.
- `CURRENCY_ID` VARCHAR — Currency of the request (dim_currencies.currency_sk), normally the club's local currency. The request carries no amount.
- `REQUEST_CODE` VARCHAR — Request reference, e.g. PR02357.
- `REQUEST_STATE_ID` INT — Current request status (dim_request_states.request_state_sk): 2 draft (being prepared), 5 to_approve (submitted), 6 accounting_approve (waiting for accounting; meaning not confirmed), 1 approved, 4 done (handled by purchasing), 3 rejected. Empty while a request sits in inventory_approved, a stock-check step some clubs use that the lookup lacks.
- `OFFER_COUNT` INT — Number of supplier offers (draft RFQs) collected for the request; 0 when none. Sum for total offers or average per request.
- `CREATED_BY` VARCHAR — Odoo user who created the request, normally the requester (dim_users.user_sk). Empty when that user is not in dim_users (archived users are not loaded).
- `UPDATED_BY` VARCHAR — Odoo user who last changed the request (dim_users.user_sk). Empty when that user is not in dim_users (archived users are not loaded).
- `CREATED_AT` INT — Day the request was raised in Odoo (YYYYMMDD; dim_date.date_key). The date to count requests by.
- `INSERT_DATE` TIMESTAMP_TZ — When the request was last changed in Odoo (Odoo write_date, Cairo time). Not our load time; the incremental load re-reads requests changed after the latest value.

### FACT_PURCHASE_REQUEST_ALLOCATIONS — 380 rows

One row per link between a purchase request line and the purchase order line that fulfils it, for example a request line for hand soap covered by one line on P03554. One request line can be split over several PO lines and one PO line can serve several request lines, so this is a many-to-many bridge with no measures: the covered and received quantities are not carried here. Built from the staging copy of Odoo `purchase.request.allocation`. Join purchase_request_line_id to fact_purchase_request_lines and purchase_line_id to fact_purchase_order_lines.purchase_order_line_id, and de-duplicate PO lines before summing their amounts through it. Links exist only when the PO line was created from the request in Odoo's purchase-request flow; POs made from supplier offers are tied to requests in fact_purchase_order_request_lifecycle instead, and this table can be nearly empty for a club that does not use the flow. Build: incremental merge on the allocation, re-reading allocations changed in Odoo since the last run (insert_date).

- `ID` VARCHAR — Warehouse key of the allocation (hash of the Odoo allocation id). One row per link.
- `PURCHASE_REQUEST_ALLOCATION_ID` INT — Odoo id of the allocation.
- `PURCHASE_REQUEST_LINE_ID` INT — Request line being fulfilled, as the Odoo id (fact_purchase_request_lines.purchase_request_line_id).
- `PURCHASE_LINE_ID` INT — PO line that fulfils it, as the Odoo id (fact_purchase_order_lines.purchase_order_line_id). Empty when the PO line no longer exists (probably deleted in Odoo).
- `PRODUCT_ID` VARCHAR — Product of the allocation (dim_odoo_products.product_sk). Empty for archived products.
- `PURCHASE_STATE_ID` INT — Status of the linked PO line (dim_purchase_states.purchase_state_sk): 2 draft, 1 purchase (confirmed), 4 done, 3 cancel. Empty while the PO is in an approval step (accounting_approve, final_approve), which the lookup lacks, or when the PO line is gone.
- `CREATED_BY` VARCHAR — Odoo user who created the allocation (dim_users.user_sk). Empty when that user is not in dim_users (archived users are not loaded).
- `UPDATED_BY` VARCHAR — Odoo user who last changed the allocation (dim_users.user_sk). Empty when that user is not in dim_users (archived users are not loaded).
- `CREATED_AT` INT — Day the allocation was created, i.e. when the request line was put on a PO (YYYYMMDD; dim_date.date_key).
- `INSERT_DATE` TIMESTAMP_TZ — When the allocation was last changed in Odoo (Odoo write_date, Cairo time). Not our load time; the incremental load re-reads allocations changed after the latest value.

### FACT_PURCHASE_REQUEST_LINES — 1,523 rows

One row per item on a purchase request, for example a quantity of hand soap for housekeeping, with the quantity requested and how much has been ordered and received against it. Built from the staging copy of Odoo `purchase.request.line`. The line has no status, department or date of its own beyond creation: join request_id to fact_purchase_requests.purchase_request_id for those, and drop rejected requests. purchased_qty and qty_done only move when the line is linked to a PO line through fact_purchase_request_allocations; requests bought through a supplier offer (draft RFQ) leave them at 0, so they understate what was bought. Quantities are in the product's unit and add up per product, not across products; available_qty is a stock snapshot and must not be summed. Build: incremental merge on the line, re-reading lines changed in Odoo since the last run (insert_date).

- `ID` VARCHAR — Warehouse key of the request line (hash of the Odoo line id). One row per line.
- `PURCHASE_REQUEST_LINE_ID` INT — Odoo id of the request line. fact_purchase_request_allocations.purchase_request_line_id joins here.
- `REQUEST_ID` INT — Purchase request the line belongs to, as the Odoo request id (fact_purchase_requests.purchase_request_id), not the warehouse key.
- `PRODUCT_ID` VARCHAR — Product requested (dim_odoo_products.product_sk). Empty for free-text lines or archived products.
- `PARTNER_ID` VARCHAR — Preferred supplier of the product from its vendor list (dim_partners.partner_sk); not necessarily the vendor finally ordered from, which is on the PO line. Empty when the product has no vendor.
- `PURCHASED_QTY` FLOAT — Quantity already put on purchase orders for this line through allocations. Can exceed product_qty. Stays 0 for lines bought through a supplier offer.
- `AVAILABLE_QTY` FLOAT — Stock on hand of the product when the line was last changed; negative when Odoo stock went below zero (custom field, meaning not confirmed). A snapshot: never sum it.
- `QTY_DONE` FLOAT — Quantity received against this line through allocations. Can exceed product_qty. Stays 0 for lines bought through a supplier offer.
- `PRODUCT_QTY` FLOAT — Quantity requested, in the product's unit. Can be 0.
- `CREATED_BY` VARCHAR — Odoo user who created the line (dim_users.user_sk). Empty when that user is not in dim_users (archived users are not loaded).
- `UPDATED_BY` VARCHAR — Odoo user who last changed the line (dim_users.user_sk). Empty when that user is not in dim_users (archived users are not loaded).
- `CREATED_AT` INT — Day the line was created in Odoo (YYYYMMDD; dim_date.date_key).
- `INSERT_DATE` TIMESTAMP_TZ — When the line was last changed in Odoo (Odoo write_date, Cairo time). Not our load time; the incremental load re-reads lines changed after the latest value.

### FACT_REQUEST_APPROVAL — 254 rows

One row per purchase request that has entries in Odoo's approval log, with the first time it reached each status and the minutes between steps, for example a request submitted at 10:00 and approved at 10:58; requests with no log entries (older ones, or never moved) have no row. Built from staging request_approval_history (Odoo `request.approval.history`) by taking the earliest action time per new status; the Snowflake table is named FACT_REQUEST_APPROVAL. Join request_id to fact_purchase_requests.purchase_request_id. Durations are calendar minutes, one value per request: average them or take the median, never sum. draft is logged only when a request is sent back for changes, so draft_at, draft_to_to_approve_mins and total_duration_mins are nearly always empty; measure the full cycle from fact_purchase_requests.created_at instead. Known issue: an incremental run re-pivots only the newest log entries and overwrites the row, so earlier timestamps (often to_approve_at and approved_at) are lost for requests that moved again later; treat an empty step as unknown, not skipped. The inventory_approved step is not captured, and the step a request was rejected at is not recorded. Build: incremental merge on the request, re-pivoting log entries changed in Odoo since the last run (created_at).

- `ID` VARCHAR — Warehouse key of the row (hash of the request id). One row per request.
- `REQUEST_ID` INT — Purchase request, as the Odoo request id (fact_purchase_requests.purchase_request_id).
- `DRAFT_AT` TIMESTAMP — First time the request was moved back to draft for changes (Cairo time). Creation is not logged, so this is empty for most requests; it is not the start of the request.
- `TO_APPROVE_AT` TIMESTAMP — First time the request was submitted for approval (Cairo time). Can be lost by the incremental rebuild (see table description).
- `APPROVED_AT` TIMESTAMP — First time the request was approved (Cairo time). Can be lost by the incremental rebuild (see table description).
- `DONE_AT` TIMESTAMP — First time the request was marked done by purchasing (Cairo time).
- `REJECTED_AT` TIMESTAMP — First time the request was rejected (Cairo time). Empty when never rejected; the step it was rejected at is not recorded.
- `ACCOUNTING_APPROVE_AT` TIMESTAMP — First time the request moved to accounting_approve, waiting for accounting (Cairo time; meaning not confirmed). Rarely used, and not part of any duration column.
- `DRAFT_TO_TO_APPROVE_MINS` INT — Minutes from draft_at to to_approve_at: how long a sent-back request took to be resubmitted. Empty unless both are set. Average, do not sum.
- `TO_APPROVE_TO_APPROVED_MINS` INT — Minutes from submission (to_approve_at) to approval (approved_at), including any accounting or inventory step in between. Empty unless both are set. Average or median, do not sum.
- `APPROVED_TO_DONE_MINS` INT — Minutes from approval (approved_at) to done (done_at): time purchasing took to handle the request. Empty unless both are set. Average or median, do not sum.
- `TOTAL_DURATION_MINS` INT — Minutes from draft_at to done_at. Despite the name not the full cycle, because draft_at is only set for sent-back requests; nearly always empty. Use fact_purchase_requests.created_at to done_at instead.
- `CREATED_AT` TIMESTAMP_TZ — Latest Odoo change time (write_date) among the log entries used when the row was last rebuilt; the incremental watermark. Not a creation date.
- `INSERT_DATE` TIMESTAMP_TZ — When dbt last rebuilt this row (Cairo time).
<!-- CATALOG:END -->
