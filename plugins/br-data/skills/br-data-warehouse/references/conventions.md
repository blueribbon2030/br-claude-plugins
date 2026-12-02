# Warehouse conventions

Rules that hold across every domain of the `DATA_WAREHOUSE` schema. The domain files assume them.

## Sources and table families

Two source families feed layer 2, and they follow different column conventions.

| Family | Source | Facts | Business date column | Row timestamp |
|---|---|---|---|---|
| App / wallet | Member mobile app, wallet ledger, Paymob card terminals | dining, academies, courts (assets), gym, personal training (performance), amenities, access, app support tickets | `TRANSACTION_CREATED_AT` INT `YYYYMMDD` (payment date), plus booking-specific keys (`JOINING_DATE`, `SLOT_DATE`, `SESSION_DATE`, `START_DATE_ID`) | `CREATED_AT`, `UPDATED_AT` timestamps |
| Odoo ERP | Odoo | leads, sale orders, helpdesk, journal entries / items, HR, purchase, POS | `CREATED_AT` INT `YYYYMMDD`, plus document dates (`DATE_ORDER`, `DATE`, `CLOSE_DATE`) | `INSERT_DATE` timestamp (load time) |

So `CREATED_AT` is a timestamp on app facts and an integer date key on Odoo facts. Check the type in the catalog before using it.

## Keys

- `<X>_SK` is a dimension's primary key: an MD5 hash string for app and Odoo dimensions, a small integer for lookup dimensions (`DIM_TRANSACTIONS_TYPES.TYPE_SK`, `DIM_BRANCHES.BRANCH_SK`, …).
- A fact's `<X>_ID` column holds that `<X>_SK`. The dimension's own `<X>_ID` is the source system's natural id and is not a join target for facts.
- Exceptions, where a fact column holds a natural id: `FACT_SALE_ORDER_LINE.ORDER_ID` → `FACT_SALE_ORDERS.ORDER_ID`; `FACT_POS_ORDER_LINES.ORDER_ID` → `FACT_POS_ORDERS.ID`; `FACT_JOURNAL_ITEMS.MOVE_ID` → `FACT_JOURNAL_ENTRIES.ID`; `FACT_HELPDESK_TICKETS.HELPDESK_ID` → `DIM_HELPDESK.HELPDESK_ID` (the raw Odoo ticket id).
- `TRANSACTION_ID` is the wallet / payment id shared by a domain's fact tables; it links a booking or order fact to its payment fact.
- People: app facts point at `DIM_MEMBERS.MEMBER_SK` (`MEMBER_ID`, `BOOKED_BY`, `BOOKED_FOR`); Odoo facts point at `DIM_PARTNERS.PARTNER_SK` (`PARTNER_ID`). The bridge between the two is `DIM_MEMBERS.ODOO_ID = DIM_PARTNERS.PARTNER_ID` (natural Odoo id; many app members have no Odoo contact). `BOOKED_BY` is the member who paid, `BOOKED_FOR` the member who attends (a parent books for a child): count athletes and subscribers on `BOOKED_FOR`.

## Dates

`DIM_DATE` has one row per day, 2019-01-01 to 2039-12-31.

- `DATE_KEY` INT `YYYYMMDD` is the join key; `DATE` is the same day as a DATE.
- `DAY_OF_WEEK` runs 0 = Sunday … 6 = Saturday. `IS_WEEKEND` is TRUE for Thursday, Friday, Saturday — the club's weekend.
- Week of month, as the dashboards slice it, is a fixed day-of-month bucket: `LEAST(CEIL(DAY_OF_MONTH / 7.0), 5)` → week 1 = days 1–7, 2 = 8–14, 3 = 15–21, 4 = 22–28, 5 = 29–end.
- A date key is NULL when the event has not happened (`CLOSE_DATE` on an open ticket). `TO_DATE(col::varchar, 'YYYYMMDD')` returns NULL for NULL.
- Days between two keys: `DATEDIFF(day, TO_DATE(a::varchar,'YYYYMMDD'), TO_DATE(b::varchar,'YYYYMMDD'))`. Subtracting the integers is wrong.
- Date keys are club-local days (Africa/Cairo).

Each fact carries several date keys and the dashboards choose one per metric (purchase date vs start date vs session date). The domain file's metric table names the column the dashboard uses, because the same metric on another date key gives another number. Courts and academies answers carry the metric on both the payment date and the activity date (house rule Two date bases); every other domain uses the dashboard's column.

## Lookup values

Small lookups are stable enough to filter by id.

| Lookup | Values |
|---|---|
| `DIM_TRANSACTIONS_STATUS.STATUS_SK` | 1 success, 2 failed, 3 pending |
| `DIM_TRANSACTIONS_TYPES.TYPE_SK` | 1 purchase, 2 refund, 3 cash_in, 4 cash_out, 5 recharge, 6 transfer |
| `DIM_PAYMENTS_METHOD.PAYMENT_METHOD_SK` | 1 wallet, 2 visa, 3 app, 4 counter |
| `DIM_PAYMENTS_MEDIUM.PAYMENT_MEDIUM_SK` | 1 app, 2 qr, 3 nfc, 4 admin_panel |
| `DIM_MODULES.MODULE_SK` | 1 dining, 2 academies, 3 assets_rental, 4 trainings, 5 gym, 6 wallet, 7 guest_invitation, 8 events, 9 bills, 10 pos |
| `DIM_DELIVERY_METHOD.DELIVERY_METHOD_SK` | 1 pickup, 2 delivery |
| `DIM_DINING_STAGES.DINING_STAGE_SK` | 1 in_preparation, 2 ready_for_pickup, 3 delivery_accepted, 4 delivery_picked_up, 5 delivered, 6 cancelled |
| `DIM_ASSESSMENTS_STATUS.STATUS_SK` | 1 accepted, 2 cancelled, 3 pending |
| `DIM_LINE_STATES.STATE_SK` (sale orders and lines) | 1 sale, 2 draft, 3 cancel, 4 sent |
| `DIM_MEMBER_BRIDGE_TYPES.BRIDGE_SK` | 1 new_member, 2 central, 3 family_member |
| `DIM_ACCOUNTING_STATES.STATE_SK` (journals, HR, PDC) | 1 posted, 2 draft, 3 cancel, 4 sale, 5 sent, 6 bounce, 7 deposit, 8 done, 9 register, 10 return, 11 confirm, 12 refuse, 13 validate, 14 closed, 15 progress, 16 approved, 17 rejected, 18 to_approve |
| `DIM_ORDER_STATES.ORDER_STATE_SK` (purchase orders) | 1 accounting_approve, 2 draft, 3 cancel, 4 done, 5 final_approve, 6 purchase, 7 sent |
| `DIM_PURCHASE_STATES.PURCHASE_STATE_SK` | 1 purchase, 2 draft, 3 cancel, 4 done |
| `DIM_REQUEST_STATES.REQUEST_STATE_SK` | 1 approved, 2 draft, 3 rejected, 4 done, 5 to_approve, 6 accounting_approve |
| `DIM_DRAFT_RFQ_STATES.DRAFT_RFQ_STATE_SK` | 1 approved, 2 draft, 3 rejected |
| `DIM_INVOICE_STATES.INVOICE_STATE_SK` | 1 to invoice, 2 no, 3 invoiced |
| `DIM_BRANCHES.BRANCH_SK` | 1 branch_a … 5 branch_f (placeholder names) |

Lookups sourced from Odoo or the app (CRM stages, helpdesk stages, academies, restaurants) differ per tenant: filter those by name through a join, and read the names from the dimension first.

## Money

- Amounts are in the club's local currency (Egyptian pounds), unconverted. Report them as EGP.
- A refund is a separate successful row with `TRANSACTION_TYPE_ID = 2` and a positive amount; it is dated when the refund happened, not when the purchase did.
- Wallet facts exclude settlement transfers by construction. Types 3–6 (cash in / out, recharge, transfer) are wallet movements, not revenue.
- Payment facts (`FACT_*_TRANSACTIONS`) are the revenue source of truth. Booking / order facts (`FACT_*_BOOKINGS`, `FACT_DINING_ORDERS*`) describe what was bought and carry counts and attributes.

## Fan-out facts

These tables copy a parent fact and multiply its rows. Each has one summable money column.

| Table | Grain | Sum this | Never sum | Count entities with |
|---|---|---|---|---|
| `FACT_ACADEMIES_TRANSACTIONS_SPORTS` | wallet transaction × sport × plan month | `PERIOD_ALLOCATED_AMOUNT` | `AMOUNT`, `ALLOCATED_AMOUNT` | `COUNT(DISTINCT ID)` |
| `FACT_ACADEMIES_BOOKINGS_SPORTS` | booking × sport × plan month | `PERIOD_ALLOCATED_TOTAL` | `TOTAL`, `ALLOCATED_TOTAL` | `COUNT(DISTINCT ID)` bookings, `COUNT(DISTINCT BOOKED_FOR)` athletes |
| `FACT_GYM_TRANSACTIONS_PERIODS`, `FACT_GYM_BOOKINGS_PERIODS` | parent row × plan month | `PERIOD_AMOUNT` | `AMOUNT` | `COUNT(DISTINCT ID)` |
| `FACT_GYM_*_PER_MEMBER` | parent row × covered member | `AMOUNT` (only the primary row carries it) | — | rows = seats; `IS_PRIMARY_MEMBER` marks the real member |
| `FACT_JOURNAL_ITEMS` | move line × analytic account | `BALANCE`, `DEBIT`, `CREDIT` only after de-duplicating to one row per `ID`, or weight by `ANALYTIC_PERCENTAGE / 100` | raw sums when a line has several analytic accounts | `COUNT(DISTINCT ID)` |

On the `_SPORTS` and `_PERIODS` tables the date column picks the accounting basis: group by `TRANSACTION_CREATED_AT` for cash received on the payment date, by `PERIOD_START_DATE` for revenue recognised in the month the plan covers.

## Test and deleted rows

- `IS_TESTING` exists on `DIM_MEMBERS`, `DIM_ACADEMIES`, `DIM_RESTAURANTS`, `DIM_ASSETS_ACTIVITIES`, `DIM_PERFORMANCE_SPORTS`, `DIM_GYM_SUBSCRIPTION_PLANS`. Facts keep test members' rows.
- Dimension rows are soft-deleted: `DELETED_AT IS NOT NULL` means deleted, `IS_ACTIVE = FALSE` means switched off. Facts still reference them, so keep the join and filter only when the question is about what is currently offered.
- Names in app dimensions carry stray spaces and inconsistent case (`'Basketball Academy '`). Match with `TRIM(name) ILIKE '...'`.

## Period comparisons

The dashboards derive comparison measures from each base metric. Reproduce them in SQL by computing the base metric over two date ranges.

| Dashboard suffix | Meaning |
|---|---|
| `MoM` | The same metric over the period of equal length immediately before the selected one (one month selected → previous month; three months → the three before). |
| `YoY` | The same dates one year earlier. |
| `PW` | The previous week-of-month bucket(s), stepping across month ends. |
| `YTD` | 1 January of the current year through the end of the current month, ignoring the selected period. |
| `Change`, `Change %` | `current − previous`, and that divided by `ABS(previous)`. |
| `Arrow`, `Status`, `Background`, `HTML`, `Debug` | Presentation helpers with no business meaning. |

Ratios divide with `NULLIF(denominator, 0)`; the dashboards show 0 or blank when the denominator is empty.

## Outside the warehouse

- **Budgets and targets** (F&B budget, sports budgets, MX targets) live in SharePoint Excel files that Power BI loads directly. Budget-vs-actual questions need the budget figures supplied by the user.
- **Paymob payouts / settlements** to the bank are not loaded.
- **Churn, retention cohort and sport-combination tables** are calculated inside Power BI; `academies.md` gives their definitions for rebuilding in SQL.

## Freshness

Pipelines load daily. `ETL_CONFIG.TABLE_COUNT` logs every source-table load; the dashboards show its latest `INSERT_DATE` as the data date.

```sql
SELECT MAX(INSERT_DATE) AS last_load_at
FROM ETL_CONFIG.TABLE_COUNT;
```

State the data date when the question is about today, this week, or the current month.

## Tenant differences

The schema is identical across tenants; content and a few mappings are not.

- Metric definitions come from the Owest dashboards, the only ones under source control so far. They apply to KODE and RYZE as written, except where a definition filters on a name (a restaurant, an Odoo product, an academy): read that tenant's names from the dimension and substitute.
- Merchant and terminal mappings inside `FACT_DINING_TRANSACTIONS`, the wallet merchant filters of the `*_TRANSACTIONS` facts, and academy sport weights are set per tenant in dbt.
- A table can be empty for a tenant whose club does not run that system (for Owest: access events, POS, app support tickets, amenities). `FACT_AMENITIES_TRANSACTIONS` is populated for RYZE only.
- Owest launched on 2026-01-25, and its dashboards ignore academy and court activity before that date (`DATE_KEY >= 20260125`). Apply that floor when reproducing an Owest dashboard total; it is not a rule for other tenants.

## Reading a DAX measure

When a user pastes a DAX measure and asks for the same number in SQL:

| DAX | SQL |
|---|---|
| `CALCULATE(agg, T[col] = v, …)` | `agg` with `WHERE col = v AND …` |
| `USERELATIONSHIP(DIM_DATE[DATE_KEY], T[some_date])` | date the metric by `some_date` instead of the default date column |
| `DISTINCTCOUNT(T[c])` | `COUNT(DISTINCT c)` |
| `DIVIDE(a, b)` | `a / NULLIF(b, 0)` |
| `T[c] IN VALUES(other[c])` / `CONTAINS(...)` | `c IN (SELECT c FROM other WHERE …)` |
| `SAMEPERIODLASTYEAR`, `DATEADD(…, -n, MONTH)` | the same query over the shifted date range |
| `ISBLANK(x)` | `x IS NULL` |
| `RELATED(Dim[c])` | join to the dimension on its `_SK` |
