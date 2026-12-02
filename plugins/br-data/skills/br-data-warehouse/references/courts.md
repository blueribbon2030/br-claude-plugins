# Courts and facility rentals

Court and facility rentals booked through the app (the `assets` tables): slots booked, cancellations, rental revenue, peak hours. Behind the Courts pages of the Sports dashboard.

An activity (`DIM_ASSETS_ACTIVITIES`: Padel, Football, Basketball, Squash) groups assets (`DIM_ASSETS`: the individual courts); each asset offers time slots (`DIM_ASSETS_SLOTS`). A member books one or more slots in a booking and pays from the wallet.

## Which table answers what

| Question | Table | Grain |
|---|---|---|
| Rental revenue and refunds | `FACT_ASSETS_TRANSACTIONS` | one wallet transaction |
| Slots booked, cancellations, utilisation by court / day / hour | `FACT_ASSETS_BOOKINGS` | one booked slot |
| Slots offered, prices, availability | `DIM_ASSETS_SLOTS` | one time slot of a court |

## Join map

```
FACT_ASSETS_BOOKINGS
  .ASSET_ACTIVITY_ID -> DIM_ASSETS_ACTIVITIES.ASSET_ACTIVITY_SK
  .ASSET_ID          -> DIM_ASSETS.ASSET_SK
  .SLOT_ID           -> DIM_ASSETS_SLOTS.SLOT_SK
  .BOOKED_BY / .BOOKED_FOR -> DIM_MEMBERS.MEMBER_SK
  .SLOT_DATE (play date), .TRANSACTION_CREATED_AT (payment date) -> DIM_DATE.DATE_KEY
  .START_TIME        TIME the slot starts
FACT_ASSETS_TRANSACTIONS
  .ASSET_ACTIVITY_ID, .ASSET_ID, .BOOKED_BY / .BOOKED_FOR as above
  .MERCHANT_ID       -> DIM_MERCHANTS.MERCHANT_SK
  .PAYMENT_METHOD_ID / .PAYMENT_MEDIUM_ID -> DIM_PAYMENTS_METHOD / _MEDIUM
  .TRANSACTION_CREATED_AT -> DIM_DATE.DATE_KEY
```

The dashboard dates **bookings by `SLOT_DATE`** (the day played) and **revenue by `TRANSACTION_CREATED_AT`** (the day paid).

Both date bases (house rule Two date bases): `FACT_ASSETS_BOOKINGS` carries `SLOT_DATE` and `TRANSACTION_CREATED_AT`, so every bookings metric has two values. `FACT_ASSETS_TRANSACTIONS` carries `TRANSACTION_CREATED_AT` alone, so revenue has the payment-date value only.

## Metrics

Aliases: `t` = `FACT_ASSETS_TRANSACTIONS`, `b` = `FACT_ASSETS_BOOKINGS`. Purchase = type 1, refund = type 2, `ok` = status 1.

| Metric | Definition | SQL expression |
|---|---|---|
| Courts Revenue (gross) | Successful rental purchases | `SUM(IFF(t.TRANSACTION_TYPE_ID = 1, t.AMOUNT, 0))` where ok |
| Courts Refund | Successful rental refunds | `SUM(IFF(t.TRANSACTION_TYPE_ID = 2, t.AMOUNT, 0))` where ok |
| Net Courts Revenue | Gross minus refund; the figure the dashboard labels Courts Revenue | `SUM(IFF(t.TRANSACTION_TYPE_ID = 1, t.AMOUNT, -t.AMOUNT))` where type in (1, 2) and ok |
| Courts Subs (bookings) | Slots booked with a successful purchase | `COUNT(DISTINCT b.ID)` where purchase and ok |
| Courts Subs Refund | Refund transactions on bookings | `COUNT(DISTINCT b.TRANSACTION_ID)` where refund and ok |
| Courts Subs Success | Booked slots net of refunds | Courts Subs − Courts Subs Refund |
| Courts Cancel Count | Booked-slot rows flagged cancelled | `COUNT_IF(b.IS_CANCELLED = 1)` |
| Courts %Cancelled | Cancelled over booked | Courts Cancel Count / Courts Subs |
| Courts Bookings % of Day | An hour's share of the day's booked slots | Courts Subs for `HOUR(b.START_TIME)` / Courts Subs for all hours |
| Courts Peak Hour | The start hour with the most booked slots | hour with the highest Courts Subs |
| Courts Revenue First … Fifth Week | Net Courts Revenue within a week-of-month bucket | add `LEAST(CEIL(d.DAY_OF_MONTH / 7.0), 5) = n` |

The Owest dashboard adds `>= 20260125` on the metric's date to the revenue, refund and refund-count rows (see conventions, Tenant differences).

## Reference queries

Net revenue by month and activity:

```sql
SELECT d.YEAR, d.MONTH, act.NAME AS activity,
       SUM(IFF(t.TRANSACTION_TYPE_ID = 1, t.AMOUNT, 0))          AS courts_revenue_gross,
       SUM(IFF(t.TRANSACTION_TYPE_ID = 2, t.AMOUNT, 0))          AS courts_refund,
       SUM(IFF(t.TRANSACTION_TYPE_ID = 1, t.AMOUNT, -t.AMOUNT))  AS net_courts_revenue
FROM DATA_WAREHOUSE.FACT_ASSETS_TRANSACTIONS t
JOIN DATA_WAREHOUSE.DIM_DATE d ON d.DATE_KEY = t.TRANSACTION_CREATED_AT
LEFT JOIN DATA_WAREHOUSE.DIM_ASSETS_ACTIVITIES act ON act.ASSET_ACTIVITY_SK = t.ASSET_ACTIVITY_ID
WHERE t.TRANSACTION_STATUS_ID = 1 AND t.TRANSACTION_TYPE_ID IN (1, 2)
  AND t.TRANSACTION_CREATED_AT >= 20260125
GROUP BY d.YEAR, d.MONTH, act.NAME
ORDER BY d.YEAR, d.MONTH, net_courts_revenue DESC;
```

Booked slots by start hour, with each hour's share of the day:

```sql
SELECT HOUR(b.START_TIME) AS booking_hour,
       COUNT(DISTINCT b.ID) AS courts_subs,
       COUNT(DISTINCT b.ID) / NULLIF(SUM(COUNT(DISTINCT b.ID)) OVER (), 0) AS pct_of_day
FROM DATA_WAREHOUSE.FACT_ASSETS_BOOKINGS b
WHERE b.TRANSACTION_TYPE_ID = 1 AND b.TRANSACTION_STATUS_ID = 1
  AND b.SLOT_DATE BETWEEN 20260901 AND 20260930
GROUP BY HOUR(b.START_TIME)
ORDER BY courts_subs DESC;
```

Bookings and cancellations by court:

```sql
SELECT act.NAME AS activity, a.NAME AS court,
       COUNT(DISTINCT IFF(b.TRANSACTION_TYPE_ID = 1, b.ID, NULL)) AS courts_subs,
       COUNT_IF(b.IS_CANCELLED = 1)                               AS courts_cancel_count
FROM DATA_WAREHOUSE.FACT_ASSETS_BOOKINGS b
LEFT JOIN DATA_WAREHOUSE.DIM_ASSETS a              ON a.ASSET_SK = b.ASSET_ID
LEFT JOIN DATA_WAREHOUSE.DIM_ASSETS_ACTIVITIES act ON act.ASSET_ACTIVITY_SK = b.ASSET_ACTIVITY_ID
WHERE b.TRANSACTION_STATUS_ID = 1
  AND b.SLOT_DATE BETWEEN 20260901 AND 20260930
GROUP BY act.NAME, a.NAME
ORDER BY courts_subs DESC;
```

## Traps

- **A booking of several slots is several rows** sharing one `TRANSACTION_ID`. `COUNT(DISTINCT ID)` counts slots; `COUNT(DISTINCT TRANSACTION_ID)` counts bookings.
- **A cancelled slot's row carries `IS_CANCELLED = 1` and `TRANSACTION_TYPE_ID = 2`.** It usually replaces the purchase row instead of adding to it, so Courts Subs (type 1 rows) already leaves most cancelled slots out, and Courts Subs Success subtracts refunds on top of that, as the dashboard does.
- **`TRANSACTION_ID` types differ**: integer on `FACT_ASSETS_TRANSACTIONS`, text on `FACT_ASSETS_BOOKINGS`. Cast one side when joining them (`b.TRANSACTION_ID = t.TRANSACTION_ID::varchar`).
- **`DIM_ASSETS_SLOTS` is large** (every slot ever offered, booked or not). Join it by `SLOT_SK`, and filter `SLOT_DATE` (a DATE here) when scanning it for availability.
- **Utilisation** = booked slots / offered slots for the same court and day range, with offered slots from `DIM_ASSETS_SLOTS` where `IS_ACTIVE AND NOT IS_CANCELLED AND DELETED_AT IS NULL`. This is not a dashboard metric.

<!-- CATALOG:START (generated by scripts/build.py from the dbt yml; edit the yml, not this block) -->
## Table catalog

Schema `DATA_WAREHOUSE`. Row counts are a OWEST_PRODUCTION snapshot (2026-10-11): use them to spot empty tables, not as facts. `[PII]` marks personal data.

### FACT_ASSETS_BOOKINGS — 737 rows

One row per booked slot within a court or facility rental booking: a parent booking two consecutive hours of padel for a child gives two rows that share one transaction_id. Built from staging assets_bookings and assets_booked_slots, joined to the booking's payment in staging transactions and to the member, activity, slot and asset dimensions (the asset through the slot's template). Keep transaction_status_id = 1 (payment succeeded); count slots with COUNT(DISTINCT id), because a few ids repeat, and bookings with COUNT(DISTINCT transaction_id). A cancelled slot's row is updated in place to is_cancelled = 1 and transaction_type_id = 2, so Courts Subs (type 1 rows) already leaves most cancelled slots out. There is no money column: revenue comes from fact_assets_transactions, joined with b.transaction_id = t.transaction_id::varchar; date bookings by slot_date (day played) or transaction_created_at (day paid). Every join is inner, so bookings with a missing payment, member, activity (e.g. a testing activity), slot or asset drop out, while bookings deleted in the app are kept with no flag. Build: incremental merge on id; each run re-reads bookings whose booking, booked slot or payment changed since the last run.

- `ID` VARCHAR — Booked-slot key: hash of the app payment transaction id and the slot id. Count booked slots with COUNT(DISTINCT id), because a few ids repeat.
- `TRANSACTION_ID` VARCHAR — Wallet (Paymob Sync) id of the booking's payment, as text; equals fact_assets_transactions.transaction_id (a number there, so cast to join). Shared by every slot of one booking: COUNT(DISTINCT transaction_id) counts bookings. Empty when the payment never reached the wallet, e.g. a failed card payment.
- `BRANCH_ID` INT — Club branch of the payment (dim_branches.branch_sk). Branch names are placeholders, so not a meaningful breakdown yet.
- `TRANSACTION_TYPE_ID` INT — Set from the slot, not the payment: 1 = purchase (slot live), 2 = refund (slot cancelled) (dim_transactions_types.type_sk). Switched in place when a slot is cancelled. Courts Subs counts type 1 rows.
- `TRANSACTION_STATUS_ID` INT — Status of the booking's payment: 1 = success, 2 = failed, 3 = pending (dim_transactions_status.status_sk). Keep 1.
- `MODULE_ID` INT — App module of the payment (dim_modules.module_sk): 3 = assets_rental.
- `BOOKED_BY` VARCHAR — Member who made and paid for the booking (dim_members.member_sk).
- `BOOKED_FOR` VARCHAR — Member the court is booked for: the booker or a family member (dim_members.member_sk). Count players on this column.
- `SLOT_ID` VARCHAR — Time slot booked (dim_assets_slots.slot_sk).
- `SLOT_DATE` INT — Day the slot is played (YYYYMMDD; dim_date.date_key). The dashboard dates bookings by this column.
- `START_TIME` TIME — Time the slot starts, club local time. HOUR(start_time) gives the booking hour for peak-hour metrics.
- `ASSET_ACTIVITY_ID` VARCHAR — Rental activity booked, e.g. padel court rental (dim_assets_activities.asset_activity_sk).
- `ASSET_ID` VARCHAR — Court or facility booked, found through the slot's template (dim_assets.asset_sk).
- `IS_CANCELLED` INT — 1 when this booked slot was cancelled, else 0; same information as transaction_type_id = 2. Any refund is a separate row in fact_assets_transactions.
- `TRANSACTION_CREATED_AT` INT — Day the booking's payment was created (YYYYMMDD; dim_date.date_key). The payment-date basis for bookings metrics.
- `CREATED_AT` TIMESTAMP_TZ — When the booking was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the booking was last changed in the app. Empty if never edited. Drives incremental reloads.

### FACT_ASSETS_TRANSACTIONS — 741 rows

One row per wallet transaction with a court-rental merchant: a member's payment for a rental booking or the refund for a cancelled slot, for example the payment for two hours of padel. Built from the wallet ledger (staging sync_transactions), filtered to a fixed list of court and sports merchant names and excluding Settlement, then enriched through the matching app transaction (branch, payment method and medium, module) and the booking or cancellation it belongs to (members, activity, asset). Keep transaction_status_id = 1; amount is always positive, so net courts revenue = SUM(IFF(transaction_type_id = 1, amount, -amount)) over types 1 and 2, dated by transaction_created_at. The merchant list also contains a general sports-club merchant, so the table can hold academy, POS, training and dining payments (module_id other than 3, no asset_activity_id): keep rows with an asset_activity_id for court revenue. A payment covering several slots gets the asset of its latest slot; without a booking, the activity is guessed from the merchant wallet account, which several activities can share. Statuses are frozen at the first wallet load, so a pending payment may have completed later. Build: incremental merge on id; each run re-reads payments from the last three days before the latest loaded one, and payments whose booking changed.

- `ID` VARCHAR — Row key: hash of the wallet transaction id. One row per wallet transaction.
- `TRANSACTION_ID` INT — Wallet (Paymob Sync) transaction id, as a number. Matches fact_assets_bookings.transaction_id (text there, so cast to join).
- `BRANCH_ID` INT — Club branch of the matching app transaction (dim_branches.branch_sk). Empty when the wallet row has no app transaction; branch names are placeholders.
- `TRANSACTION_TYPE_ID` INT — 1 = purchase (payment for a booking), 2 = refund (money back for a cancelled slot) (dim_transactions_types.type_sk).
- `TRANSACTION_STATUS_ID` INT — 1 = success, 2 = failed, 3 = pending (dim_transactions_status.status_sk). Keep 1. Frozen at the first wallet load.
- `MERCHANT_ID` INT — Wallet merchant that received the payment or paid the refund, e.g. a court rent merchant (dim_merchants.merchant_sk). Empty when the merchant name has no row in dim_merchants.
- `AMOUNT` FLOAT — Amount in EGP, always positive; the direction comes from transaction_type_id. Summable within one type and status: net courts revenue = SUM(IFF(transaction_type_id = 1, amount, -amount)) with status 1.
- `PAYMENT_METHOD_ID` INT — How the member paid, from the app transaction (dim_payments_method.payment_method_sk): 1 = wallet. Empty when there is no app transaction.
- `PAYMENT_MEDIUM_ID` INT — Where the payment was made, from the app transaction (dim_payments_medium.payment_medium_sk): 1 = app, 3 = nfc (card or wristband tap at a terminal), 4 = admin_panel (staff). Empty when there is no app transaction.
- `MODULE_ID` INT — App module of the payment (dim_modules.module_sk): 3 = assets_rental for court bookings. Other values (academies, pos, trainings, dining, guest_invitation) are not court payments and come from a shared merchant. Empty when there is no app transaction.
- `BOOKED_BY` VARCHAR — Member who made and paid for the booking (dim_members.member_sk), from the booking or, for a refund, from the cancelled booking. Empty when no booking is found.
- `BOOKED_FOR` VARCHAR — Member the court was booked for (dim_members.member_sk). Empty when no booking is found.
- `ASSET_ACTIVITY_ID` VARCHAR — Rental activity paid for (dim_assets_activities.asset_activity_sk): from the booking, else guessed from the merchant wallet account, which several activities can share. Empty for non-court payments: keep rows with it filled for court revenue.
- `ASSET_ID` VARCHAR — Court or facility paid for (dim_assets.asset_sk); for a booking of several slots, the asset of its latest slot. Empty when no booking is found.
- `TRANSACTION_CREATED_AT` INT — Day of the wallet transaction (YYYYMMDD; dim_date.date_key). The dashboard dates courts revenue by this column.
- `CREATED_AT` TIMESTAMP_TZ — When the wallet transaction happened (club local time).
- `UPDATED_AT` TIMESTAMP_TZ — When the paid booking was last changed in the app, not a transaction time. Empty for refunds and payments without a booking. Drives incremental reloads.

### DIM_ASSETS — 46 rows

One row per rentable asset in the club app: a physical court, pitch or facility, for example one padel court. Built from staging assets; academies and Performance+ sessions use the same assets, so some assets are never rented and have no rental activity. fact_assets_bookings and fact_assets_transactions join here with asset_id (asset_sk); which activity an asset is offered under is not in this table. Inactive and deleted assets stay: filter deleted_at is null (and is_active) only when asking what is offered now, and keep them when joining from facts. Check booking_capacity before any utilisation metric, because very large values mean effectively unlimited. Build: incremental merge on asset_sk; assets created or changed in the app since the last run are reloaded.

- `ASSET_SK` VARCHAR — Asset key: hash of asset_id. Facts store it in asset_id.
- `ASSET_ID` VARCHAR — Asset id in the club app (a UUID).
- `NAME` VARCHAR — Asset name shown in the app and admin panel, e.g. a court name. May carry stray spaces.
- `DISABLED_DATES` VARIANT — JSON list of dates (yyyy-MM-dd) when the asset is closed. No slots are generated on these dates.
- `BOOKING_CAPACITY` INT — Maximum member bookings per slot on this asset (1 = one group at a time). Members cannot book a full slot; staff can. Very large values mean effectively unlimited.
- `INVITATION_CAPACITY` INT — Number of places on the asset for invited guests. Not used by the booking logic (meaning not confirmed).
- `IS_ACTIVE` BOOLEAN — Whether the asset is currently available for booking.
- `CREATED_AT` TIMESTAMP_TZ — When the asset was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the asset was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the asset was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_ASSETS_ACTIVITIES — 4 rows

One row per rental activity in the club app: a bookable offering under Asset Rentals, for example padel court rental or squash court rental. Built from staging assets_activities. Facts join here with asset_activity_id (asset_activity_sk); merchant_username is the wallet merchant account that receives the activity's payments, which fact_assets_transactions uses to attribute payments that have no booking (several activities can share one account). Activities that were testing, inactive or deleted when loaded are missing, so bookings on them drop out of fact_assets_bookings, and is_active, is_testing and deleted_at here can be out of date. Names carry stray spaces and inconsistent case: match with TRIM(name) ILIKE. Build: incremental merge on asset_activity_sk; each run loads activities created or changed since the last run, but only those active, not testing and not deleted (a full refresh loads them all).

- `ASSET_ACTIVITY_SK` VARCHAR — Activity key: hash of asset_activity_id. Facts store it in asset_activity_id.
- `ASSET_ACTIVITY_ID` VARCHAR — Activity id in the club app (a UUID).
- `NAME` VARCHAR — Activity name shown in the app, e.g. a padel or squash court rental. Stray spaces and inconsistent case: match with TRIM(name) ILIKE.
- `ACTIVITY_ODOO_ID` VARCHAR — Reference to a matching Odoo activity or product typed by staff. Not used by the app and usually a placeholder such as 0 (meaning not confirmed).
- `EQUIPMENTS_ODOO_ID` VARCHAR — Not filled today. Intended: Odoo id of the rentable equipment offered with this activity.
- `MERCHANT_USERNAME` VARCHAR — Wallet (Paymob Sync) merchant account that receives this activity's payments and pays its refunds. Matches the wallet ledger's from_badge / to_badge; several activities can share one account.
- `SETTINGS` VARIANT — JSON of booking rules: min_age_book, days_view_slots, days_book_advance, allow_equipment_rental, cancellation_hours, cancellation_fees_percentage, cancellation_fees_fixed. Refund on cancellation = 0 inside cancellation_hours of the start, otherwise slot price x cancellation_fees_percentage / 100 - cancellation_fees_fixed.
- `IS_ACTIVE` BOOLEAN — Whether the activity is offered for booking. Normally true here, because incremental runs skip inactive activities; a row is not updated after its activity is switched off.
- `IS_TESTING` BOOLEAN — True = hidden from regular members (only staff and testers see it). Normally false here, because incremental runs skip testing activities.
- `CREATED_AT` TIMESTAMP_TZ — When the activity was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the activity was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the activity was deleted in the app (soft delete). Normally empty here, because incremental runs skip deleted activities, so a later deletion is not reflected.

### DIM_ASSETS_SLOTS — 88,034 rows

One row per bookable time slot: one asset on one date and time window, with its price, for example one padel court on a given day from 18:00 to 19:00. Built from staging assets_slots; slots are generated from the asset's templates before anyone books them, so the table holds every slot ever offered, booked or not, and is large (filter slot_date). The asset is not on the row: take asset_id from fact_assets_bookings, or go through assets_template_id to staging assets_templates.asset_id. When a template changes, future slots are soft-deleted and regenerated, and some deleted slots still carry bookings: filter deleted_at is null for the current calendar (offered slots for utilisation: is_active and not is_cancelled and deleted_at is null), but keep deleted slots when joining from facts. price is the list price before member discounts, not revenue, and used_capacity is unreliable: count booked slots in fact_assets_bookings instead. Build: incremental merge on slot_sk; slots created or changed in the app since the last run are reloaded.

- `SLOT_SK` VARCHAR — Slot key: hash of slot_id. fact_assets_bookings.slot_id holds this value.
- `SLOT_ID` VARCHAR — Slot id in the club app (a UUID).
- `ASSETS_TEMPLATE_ID` VARCHAR — Template that generated the slot, as the app id (staging assets_templates.id; there is no template dimension). Go through it to reach the asset.
- `SLOT_DATE` DATE — Day of the slot, as a DATE (not an integer key).
- `START_TIME` TIME — Time the slot starts, club local time.
- `END_TIME` TIME — Time the slot ends, club local time. 00:00 means it ends at midnight.
- `PRICE` FLOAT — List price of the slot before any member discount, copied from its template; a later price change updates only unbooked slots. Some slots are free (0). Not revenue.
- `USED_CAPACITY` INT — Number of current bookings on the slot: +1 when booked, -1 when a booked slot is cancelled. Drifts (some values are negative or out of step with the bookings), so count booked slots in fact_assets_bookings instead.
- `IS_ACTIVE` BOOLEAN — Whether the slot can be booked. Inactive slots are also deleted.
- `IS_CANCELLED` BOOLEAN — Not used today (always false). Intended: the club cancelled the slot itself.
- `CREATED_AT` TIMESTAMP_TZ — When the slot was generated in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the slot was last changed in the app, e.g. a capacity or price update. Empty if never changed.
- `DELETED_AT` TIMESTAMP_TZ — When the slot was deleted in the app (soft delete), e.g. after a template change; the row stays here and may still carry bookings. Empty = not deleted.
<!-- CATALOG:END -->
