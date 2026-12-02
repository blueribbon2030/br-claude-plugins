# Personal training

Personal-training and coaching sold through the app (the `performance` tables): packages of sessions, single sessions, trainers, session capacity. Behind the PT pages of the Sports dashboard.

A sport (`DIM_PERFORMANCE_SPORTS`: Padel, Swimming, Yoga, Outdoor Gym) offers services (`DIM_PERFORMANCE_SERVICES`, often one per coach). A member either buys a package (`DIM_PERFORMANCE_PACKAGES`: N sessions, expiry) and books sessions against it, or books a single session with no package.

## Which table answers what

| Question | Table | Grain |
|---|---|---|
| PT revenue and refunds; packages purchased | `FACT_PERFORMANCE_TRANSACTIONS` | one wallet transaction |
| Sessions booked, cancelled, used; trainer workload | `FACT_PERFORMANCE_BOOKINGS` | one booked session |
| Session capacity and fill rate | `FACT_PERFORMANCE_SPORTS_SESSIONS` | one scheduled session |

## Join map

```
FACT_PERFORMANCE_TRANSACTIONS / FACT_PERFORMANCE_BOOKINGS
  .PERFORMANCE_SPORT_ID   -> DIM_PERFORMANCE_SPORTS.SPORT_SK
  .PERFORMANCE_SERVICE_ID -> DIM_PERFORMANCE_SERVICES.SERVICE_SK
  .PERFORMANCE_PACKAGE_ID -> DIM_PERFORMANCE_PACKAGES.PACKAGE_SK   (the package product)
  .BOOKED_PACKAGE_ID      one purchased package instance; shared by its purchase transaction,
                          its refund, and every session booked against it. NULL = single session.
  .TRAINER_ID             -> DIM_TRAINERS.TRAINER_SK
  .BOOKED_BY / .BOOKED_FOR -> DIM_MEMBERS.MEMBER_SK
  .MERCHANT_ID            -> DIM_MERCHANTS.MERCHANT_SK
  .TRANSACTION_CREATED_AT (payment date), .SESSION_DATE (bookings), .EXPIRY_DATE -> DIM_DATE.DATE_KEY
FACT_PERFORMANCE_SPORTS_SESSIONS
  .PERFORMANCE_SPORT_ID, .PERFORMANCE_SERVICE_ID, .TRAINER_ID as above;  .SESSION_DATE -> DIM_DATE.DATE_KEY
```

The dashboard dates every PT metric by `TRANSACTION_CREATED_AT` (purchase date). Use `SESSION_DATE` for questions about when sessions take place.

## Metrics

Aliases: `t` = `FACT_PERFORMANCE_TRANSACTIONS`, `b` = `FACT_PERFORMANCE_BOOKINGS`. Purchase = type 1, refund = type 2, `ok` = status 1.

| Metric | Definition | SQL expression |
|---|---|---|
| Net Coaching Refund | Successful PT refunds | `SUM(IFF(t.TRANSACTION_TYPE_ID = 2, t.AMOUNT, 0))` where ok |
| Net Coaching Revenue | Successful PT purchases minus refunds | `SUM(IFF(t.TRANSACTION_TYPE_ID = 1, t.AMOUNT, -t.AMOUNT))` where type in (1, 2) and ok |
| PT Bookings Success | PT packages purchased: packages with a successful purchase and no successful refund, plus every single session booked without a package (each counts as a one-session package). Test members excluded. Dated by purchase. | see query below |
| PT Package Sessions | Sessions inside those packages | `NUM_SESSIONS` per package + 1 per single session |
| PT Sessions Used | Sessions consumed from those packages, capped at package size | latest `USED_SESSIONS` on the package's bookings, else on its purchase; single sessions cap at 1 |
| PT Sessions Remaining | Sessions not yet used | PT Package Sessions − PT Sessions Used |
| PT Package Utilization % | Share of package sessions used | PT Sessions Used / PT Package Sessions |
| PT Bookings Cancelled | Booked-session rows refunded | `COUNT_IF(b.TRANSACTION_TYPE_ID = 2)` where ok |
| Customer Type: New / Renewals | A successful booked session is New when it falls on the member's first session date, otherwise Renewals | compare `b.SESSION_DATE` with `MIN(b.SESSION_DATE) OVER (PARTITION BY b.BOOKED_FOR)` among ok rows |
| PT Package Size | Sessions in the package: `DIM_PERFORMANCE_PACKAGES.NUMBER_OF_SESSIONS`, else `NUM_SESSIONS`; single sessions are size 1 | — |

## Reference queries

Net coaching revenue by month and sport:

```sql
SELECT d.YEAR, d.MONTH, s.NAME AS sport,
       SUM(IFF(t.TRANSACTION_TYPE_ID = 1, t.AMOUNT, -t.AMOUNT)) AS net_coaching_revenue,
       SUM(IFF(t.TRANSACTION_TYPE_ID = 2, t.AMOUNT, 0))         AS net_coaching_refund
FROM DATA_WAREHOUSE.FACT_PERFORMANCE_TRANSACTIONS t
JOIN DATA_WAREHOUSE.DIM_DATE d ON d.DATE_KEY = t.TRANSACTION_CREATED_AT
LEFT JOIN DATA_WAREHOUSE.DIM_PERFORMANCE_SPORTS s ON s.SPORT_SK = t.PERFORMANCE_SPORT_ID
WHERE t.TRANSACTION_STATUS_ID = 1 AND t.TRANSACTION_TYPE_ID IN (1, 2)
GROUP BY d.YEAR, d.MONTH, s.NAME
ORDER BY d.YEAR, d.MONTH, net_coaching_revenue DESC;
```

Packages purchased, sessions, usage and utilisation by purchase month:

```sql
WITH refunded AS (
    SELECT DISTINCT BOOKED_PACKAGE_ID
    FROM DATA_WAREHOUSE.FACT_PERFORMANCE_TRANSACTIONS
    WHERE TRANSACTION_TYPE_ID = 2 AND TRANSACTION_STATUS_ID = 1 AND BOOKED_PACKAGE_ID IS NOT NULL
), used_on_bookings AS (
    SELECT BOOKED_PACKAGE_ID, MAX(USED_SESSIONS) AS used_sessions
    FROM DATA_WAREHOUSE.FACT_PERFORMANCE_BOOKINGS
    WHERE BOOKED_PACKAGE_ID IS NOT NULL
    GROUP BY BOOKED_PACKAGE_ID
), packages AS (
    SELECT t.BOOKED_PACKAGE_ID,
           MIN(t.TRANSACTION_CREATED_AT) AS purchase_date,
           MAX(t.NUM_SESSIONS)           AS num_sessions,
           MAX(t.USED_SESSIONS)          AS used_on_purchase
    FROM DATA_WAREHOUSE.FACT_PERFORMANCE_TRANSACTIONS t
    LEFT JOIN DATA_WAREHOUSE.DIM_MEMBERS m ON m.MEMBER_SK = t.BOOKED_FOR
    WHERE t.TRANSACTION_TYPE_ID = 1 AND t.TRANSACTION_STATUS_ID = 1
      AND t.BOOKED_PACKAGE_ID IS NOT NULL
      AND COALESCE(m.IS_TESTING, FALSE) = FALSE
      AND t.BOOKED_PACKAGE_ID NOT IN (SELECT BOOKED_PACKAGE_ID FROM refunded)
    GROUP BY t.BOOKED_PACKAGE_ID
), units AS (
    SELECT p.purchase_date, p.num_sessions,
           LEAST(COALESCE(u.used_sessions, p.used_on_purchase, 0), p.num_sessions) AS used_sessions
    FROM packages p
    LEFT JOIN used_on_bookings u ON u.BOOKED_PACKAGE_ID = p.BOOKED_PACKAGE_ID
    UNION ALL
    SELECT b.TRANSACTION_CREATED_AT, 1, LEAST(COALESCE(b.USED_SESSIONS, 0), 1)
    FROM DATA_WAREHOUSE.FACT_PERFORMANCE_BOOKINGS b
    LEFT JOIN DATA_WAREHOUSE.DIM_MEMBERS m ON m.MEMBER_SK = b.BOOKED_FOR
    WHERE b.BOOKED_PACKAGE_ID IS NULL
      AND b.TRANSACTION_TYPE_ID = 1 AND b.TRANSACTION_STATUS_ID = 1 AND b.IS_CANCELLED = 0
      AND COALESCE(m.IS_TESTING, FALSE) = FALSE
)
SELECT d.YEAR, d.MONTH,
       COUNT(*)                                        AS pt_bookings_success,
       SUM(u.num_sessions)                             AS pt_package_sessions,
       SUM(u.used_sessions)                            AS pt_sessions_used,
       SUM(u.num_sessions) - SUM(u.used_sessions)      AS pt_sessions_remaining,
       SUM(u.used_sessions) / NULLIF(SUM(u.num_sessions), 0) AS pt_package_utilization
FROM units u
JOIN DATA_WAREHOUSE.DIM_DATE d ON d.DATE_KEY = u.purchase_date
GROUP BY d.YEAR, d.MONTH
ORDER BY d.YEAR, d.MONTH;
```

Session fill rate by trainer:

```sql
SELECT tr.FULL_NAME AS trainer,
       COUNT(*)                                             AS sessions,
       SUM(s.CAPACITY)                                      AS capacity,
       SUM(COALESCE(s.USED_CAPACITY, 0))                    AS used_capacity,
       SUM(COALESCE(s.USED_CAPACITY, 0)) / NULLIF(SUM(s.CAPACITY), 0) AS fill_rate
FROM DATA_WAREHOUSE.FACT_PERFORMANCE_SPORTS_SESSIONS s
LEFT JOIN DATA_WAREHOUSE.DIM_TRAINERS tr ON tr.TRAINER_SK = s.TRAINER_ID
WHERE s.SESSION_DATE BETWEEN 20260901 AND 20260930
GROUP BY tr.FULL_NAME
ORDER BY sessions DESC;
```

## Traps

- **A package appears on many rows.** Its purchase, its refund and each booked session all carry the same `BOOKED_PACKAGE_ID`; count packages with `COUNT(DISTINCT BOOKED_PACKAGE_ID)`, never rows.
- **`NUM_SESSIONS` and `USED_SESSIONS` are package-level values repeated on each row**, a running snapshot rather than per-session increments. Take `MAX` per package; summing them across rows overstates.
- **Test services and packages exist** in the dimensions (names containing `test`). Revenue metrics keep them; the package metrics drop test members only.
- **`DIM_PERFORMANCE_SPORTS` is not `DIM_SPORTS`** (academies). The two share sport names but not keys.
- **Trainer** is known for session bookings; a package purchase with no session yet has `TRAINER_ID` NULL.

<!-- CATALOG:START (generated by scripts/build.py from the dbt yml; edit the yml, not this block) -->
## Table catalog

Schema `DATA_WAREHOUSE`. Row counts are a OWEST_PRODUCTION snapshot (2026-10-11): use them to spot empty tables, not as facts. `[PII]` marks personal data.

### FACT_PERFORMANCE_BOOKINGS — 90 rows

One row per booked Performance+ session, for example each of the two Tennis PT sessions a parent booked for a child in one checkout, with the session date, trainer and, when the session was drawn from a prepaid package, that package; there is no amount, so take revenue from fact_performance_transactions. Built from the app's bookings and booked sessions (staging performance_bookings, performance_booked_sessions) with the session slot, its schedule template and trainer, the package purchase and the booking's payment (transactions, sync_transactions). Filter transaction_status_id = 1, because bookings whose payment failed or stayed pending (abandoned checkouts) are kept; transaction_type_id = 2, the same as is_cancelled = 1, marks a cancelled session and feeds PT Bookings Cancelled. Attendance is not tracked: staff rarely mark it, so a past session that is not cancelled only means booked, not attended or no-show. num_sessions and used_sessions are package-level values repeated on every session of the package: take MAX per booked_package_id, never SUM. Booked sessions of sports missing from dim_performance_sports are left out, and a booking that spans several services gets its first session's service and sport on every row. Build: incremental merge on id; bookings whose booking row, booked sessions or payment changed since the last run are re-read.

- `ID` VARCHAR — Key of the row: hash of the booking's app payment (transactions.id) and the session slot. One row per booked session.
- `TRANSACTION_ID` VARCHAR — Wallet transaction id of the booking's payment (Paymob Sync id); matches fact_performance_transactions.transaction_id. Empty when nothing went through the wallet, e.g. sessions fully covered by a package.
- `BRANCH_ID` INT — Club branch of the payment (dim_branches.branch_sk).
- `TRANSACTION_TYPE_ID` INT — Not a payment type here: 1 = session booked and not cancelled, 2 = session cancelled (purchase / refund codes of dim_transactions_types.type_sk). Same as is_cancelled. Some cancelled sessions have no cancellation record or refund behind them.
- `TRANSACTION_STATUS_ID` INT — Status of the booking's payment (dim_transactions_status.status_sk): 1 success, 2 failed, 3 pending. Failed and pending are abandoned checkouts (deleted in the app); keep 1.
- `MERCHANT_ID` INT — Wallet merchant that received the payment (dim_merchants.merchant_sk). Empty when nothing went through the wallet or the merchant is not in dim_merchants.
- `PAYMENT_METHOD_ID` INT — How the booking was paid (dim_payments_method.payment_method_sk): 1 wallet.
- `PAYMENT_MEDIUM_ID` INT — Where it was booked (dim_payments_medium.payment_medium_sk): 1 app (member app) or 4 admin_panel (staff).
- `MODULE_ID` INT — App service of the payment (dim_modules.module_sk): 4 trainings. Mostly empty because the app's module value 'performance' is missing from dim_modules; do not filter on it.
- `BOOKED_BY` VARCHAR — Member who made and paid for the booking, often a parent (dim_members.member_sk).
- `BOOKED_FOR` VARCHAR — Member who attends the session (dim_members.member_sk). Same as booked_by or a family member.
- `PERFORMANCE_SPORT_ID` VARCHAR — Sport of the booking (dim_performance_sports.sport_sk), taken from the booking's service. A booking that spans several services gets the first session's sport on every row.
- `TRAINER_ID` VARCHAR — Trainer of the session slot, from its schedule template (dim_trainers.trainer_sk).
- `PERFORMANCE_SERVICE_ID` VARCHAR — Service of the booking (dim_performance_services.service_sk): the first session's service, repeated on every session of the booking.
- `PERFORMANCE_PACKAGE_ID` VARCHAR — Package product the session was drawn from (dim_performance_packages.package_sk). Empty for sessions paid directly.
- `BOOKED_PACKAGE_ID` VARCHAR — Package purchase the session was drawn from (app performance_booked_packages.id); the same id is on the package's purchase and refund in fact_performance_transactions. Empty = single session paid directly. Count packages with COUNT(DISTINCT booked_package_id).
- `SESSION_DATE` INT — Day the session takes place (YYYYMMDD; dim_date.date_key).
- `START_TIME` TIME — Time the session starts (club local time).
- `END_TIME` TIME — Time the session ends (club local time).
- `EXPIRY_DATE` INT — Last day the package purchase can be used (YYYYMMDD; dim_date.date_key). Empty for sessions paid directly.
- `NUM_SESSIONS` INT — Sessions in the package purchase; 1 for a session paid directly. Package-level value repeated on each of its sessions: take MAX per booked_package_id, never SUM.
- `USED_SESSIONS` INT — Sessions booked against the package when the row was last refreshed, so later rows of the same package can show higher values: take MAX per booked_package_id, never SUM. Counts bookings, not attendance. Fixed at 1 for a session paid directly, even when cancelled.
- `IS_CANCELLED` INT — 1 = the booked session was cancelled (by the member or staff), 0 = still booked. 0 does not mean attended: attendance is rarely marked.
- `TRANSACTION_CREATED_AT` INT — Day of the booking's payment, i.e. the booking day (YYYYMMDD; dim_date.date_key). The dashboard dates PT metrics by this; use session_date for when sessions take place.
- `CREATED_AT` TIMESTAMP_TZ — When the booking (checkout) was made in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the booking was last changed in the app. Empty if never changed; session cancellations do not change it.

### FACT_PERFORMANCE_SPORTS_SESSIONS — 744 rows

One row per Performance+ session slot with its capacity and fill, for example a one-hour Tennis PT slot on a given day with capacity 1 and 1 place taken. Built from the app's session calendar (staging performance_sports_sessions) with sport, service and trainer from the slot's schedule template. It keeps every slot ever generated, including future and soft-deleted ones (replaced when a template changed), and has no deleted flag: for the real calendar join dim_performance_sports_sessions on sport_session_id = sport_session_sk and keep deleted_at IS NULL and is_active = true. used_capacity is the app's own counter and drifts from the real bookings on some slots (it can be negative or above capacity), so fill rates are approximate; compute them as SUM(used_capacity) / SUM(capacity), never by averaging utilization_percentage. Most generated slots are never booked, so fill rates are low by nature. Build: incremental merge on id; slots whose own row, template or trainer assignment changed since the last run are re-read.

- `ID` VARCHAR — Key of the slot: hash of the app session id. Same value as sport_session_id.
- `SPORT_SESSION_ID` VARCHAR — The slot in dim_performance_sports_sessions (sport_session_sk); join there for deleted_at.
- `PERFORMANCE_SPORT_ID` VARCHAR — Sport of the slot's service (dim_performance_sports.sport_sk). Empty when the sport is missing from dim_performance_sports.
- `PERFORMANCE_SERVICE_ID` VARCHAR — Service the slot belongs to, from its schedule template (dim_performance_services.service_sk).
- `TRAINER_ID` VARCHAR — Trainer assigned to the slot's schedule template (dim_trainers.trainer_sk).
- `SESSION_DATE` INT — Day of the slot (YYYYMMDD; dim_date.date_key). Empty on some deleted slots; deleted slots can carry dates outside dim_date.
- `START_TIME` TIME — Time the slot starts (club local time).
- `END_TIME` TIME — Time the slot ends (club local time).
- `CAPACITY` INT — Maximum number of members who can book the slot. Safe to SUM across slots.
- `USED_CAPACITY` INT — Places taken according to the app's counter (+1 per booking, -1 per cancellation). Drifts from the count of non-cancelled bookings on some slots and can be negative or above capacity. SUM it for fill rates, knowing the result is approximate.
- `REMAINING_CAPACITY` INT — Places still free: capacity - used_capacity. Negative when the counter is above capacity.
- `UTILIZATION_PERCENTAGE` FLOAT — used_capacity / capacity x 100 for this slot. Can exceed 100 or be negative. Do not SUM or average it; recompute from SUM(used_capacity) / SUM(capacity).
- `IS_ACTIVE` BOOLEAN — False when staff cancelled the slot; its bookings were then cancelled and refunded.
- `CREATED_AT` TIMESTAMP_TZ — When the slot was generated in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the slot was last changed in the app (booking, cancellation or capacity change). Empty if never changed.

### FACT_PERFORMANCE_TRANSACTIONS — 145 rows

One row per wallet transaction at a personal-training merchant, for example a member paying a Tennis PT session or an 8-session package from the wallet, or the refund of a cancelled session or package. Built from the wallet provider's ledger (staging sync_transactions, a fixed list of PT merchant names, settlements excluded), linked to the app payment and to the session booking, package purchase or cancellation behind it for member, sport, service, trainer and package. This is the source of coaching revenue: Net Coaching Revenue = SUM(amount) of purchases (transaction_type_id = 1) minus refunds (2) with transaction_status_id = 1; amount is always positive. The merchant list also takes in the club-wide wallet merchant, which collects academy, court-rental, POS and dining payments too: those rows have no member, sport or merchant_id, a module_id other than 4, and also appear in the academies and courts facts, so for coaching revenue keep rows with merchant_id or performance_sport_id filled, or module_id = 4. A package appears on several rows (purchase, refund) sharing booked_package_id, and a payment covering several sessions is attributed to its latest session. The wallet status is the one at first load and is not updated. Build: incremental merge on id; each run re-reads the last three days plus transactions whose booking or package changed.

- `ID` VARCHAR — Key of the row: hash of the wallet transaction id.
- `TRANSACTION_ID` VARCHAR — Wallet transaction id in Paymob Sync (sync_transactions.id). Matches fact_performance_bookings.transaction_id for session payments.
- `BRANCH_ID` INT — Club branch of the matching app payment (dim_branches.branch_sk). Empty when the wallet transaction has no app payment.
- `TRANSACTION_TYPE_ID` INT — Wallet transaction type (dim_transactions_types.type_sk): 1 purchase, 2 refund.
- `TRANSACTION_STATUS_ID` INT — Wallet status when the row was first loaded (dim_transactions_status.status_sk): 1 success, 2 failed. Not updated afterwards. Keep 1 for money that moved.
- `MERCHANT_ID` INT — Wallet merchant that received the payment or paid the refund (dim_merchants.merchant_sk), e.g. a sport's PT merchant. Empty when the merchant name is not in dim_merchants, which is always the case for the club-wide merchant.
- `AMOUNT` FLOAT — Amount moved, always positive for purchases and refunds. Safe to SUM once filtered to status 1 and to coaching rows; subtract refunds for net revenue.
- `PAYMENT_METHOD_ID` INT — How the app payment was made (dim_payments_method.payment_method_sk): 1 wallet. Empty when there is no app payment.
- `PAYMENT_MEDIUM_ID` INT — Where the app payment was made (dim_payments_medium.payment_medium_sk): 1 app, 3 nfc (card or wristband tap at a POS terminal) or 4 admin_panel. Empty when there is no app payment.
- `MODULE_ID` INT — App service the payment was for (dim_modules.module_sk): 4 trainings is coaching; 1 dining, 2 academies, 3 assets_rental, 5 gym, 7 guest_invitation and 10 pos are other services, mostly paid to the club-wide merchant. Empty when there is no app payment or the app module is 'performance', which dim_modules does not list.
- `BOOKED_BY` VARCHAR — Member who paid (dim_members.member_sk), from the session booking or its cancellation, else from the package purchase or its cancellation. Empty when nothing is linked.
- `BOOKED_FOR` VARCHAR — Member who attends the session or uses the package (dim_members.member_sk). Empty when nothing is linked.
- `PERFORMANCE_SPORT_ID` VARCHAR — Sport paid for (dim_performance_sports.sport_sk): from the booking's service, else the package's service, else the sport whose wallet merchant account matches the transaction. Empty for club-wide merchant rows and for sports missing from dim_performance_sports.
- `TRAINER_ID` VARCHAR — Trainer of the latest session the payment covers (dim_trainers.trainer_sk). Empty for package purchases and refunds and for rows with no booking.
- `PERFORMANCE_SERVICE_ID` VARCHAR — Service paid for (dim_performance_services.service_sk): the booking's service, else the first service the package covers. Empty when nothing is linked.
- `PERFORMANCE_PACKAGE_ID` VARCHAR — Package product (dim_performance_packages.package_sk): from the package purchase, the package cancellation, or the package the booked session drew from. Empty for single sessions and unlinked rows.
- `BOOKED_PACKAGE_ID` VARCHAR — Package purchase (app performance_booked_packages.id), shared by its purchase, its refund and its sessions in fact_performance_bookings. Count packages with COUNT(DISTINCT booked_package_id), never rows. Empty when no package is involved.
- `NUM_SESSIONS` INT — Sessions in the linked package purchase. Package-level value repeated on each of its rows: take MAX per booked_package_id, never SUM. Empty when no package.
- `USED_SESSIONS` INT — Sessions booked against the linked package when the row was last refreshed (a snapshot, not an increment): take MAX per booked_package_id, never SUM. Empty when no package.
- `TRANSACTION_CREATED_AT` INT — Day of the wallet transaction (YYYYMMDD; dim_date.date_key). The dashboard dates PT revenue, refunds and packages by this.
- `CREATED_AT` TIMESTAMP_TZ — When the wallet transaction happened (Cairo local time).
- `UPDATED_AT` TIMESTAMP_TZ — When the linked booking or package purchase was last changed in the app. Empty on most rows.

### DIM_PERFORMANCE_PACKAGES — 29 rows

One row per Performance+ package in the catalogue, a prepaid bundle of sessions with an expiry, for example 8 Tennis PT sessions valid for 30 days. Built from the app's packages (staging performance_packages); inactive and deleted packages stay. The facts join on performance_package_id = package_sk, while one member's purchase of a package is identified by booked_package_id in the facts. number_of_sessions is the PT Package Size used by the dashboard. Packages priced under 10 are test packages, and their purchases sit in the facts. The package's sport is not here: reach it through the services the package covers. Build: incremental merge on package_sk; packages created or changed since the last run are re-read.

- `PACKAGE_SK` VARCHAR — Key of the package in the warehouse (hash of the app package id). The facts point here through performance_package_id.
- `PACKAGE_ID` VARCHAR — Package id in the app (performance_packages.id).
- `NAME` VARCHAR — Package name shown in the member app.
- `ODOO_PRODUCT_ID` VARCHAR — Odoo product for the package. Rarely set; 0 is a placeholder, not a real product.
- `NUMBER_OF_SESSIONS` INT — Number of sessions included in the package.
- `DAYS_TO_EXPIRE` INT — How many days the package can be used after purchase: a purchase expires on purchase day + days_to_expire - 1.
- `PRICE` FLOAT — Full price of the whole package.
- `DISCOUNTED_PRICE` FLOAT — Sale price. When set, members pay this instead of price. Almost never filled.
- `IS_ACTIVE` BOOLEAN — Whether the package is on sale to members.
- `CREATED_AT` TIMESTAMP_TZ — When the package was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the package was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the package was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_PERFORMANCE_SERVICES — 17 rows

One row per Performance+ service offered under a sport, for example a private one-to-one session or a small-group class in Tennis PT; schedule templates, sessions and packages belong to services. Built from the app's services (staging performance_services); inactive and deleted services stay. The facts join on performance_service_id = service_sk. To reach the sport, join sport_id to dim_performance_sports.sport_id (the app id, not sport_sk); services of sports missing from dim_performance_sports find no match. Build: incremental merge on service_sk; services created or changed since the last run are re-read.

- `SERVICE_SK` VARCHAR — Key of the service in the warehouse (hash of the app service id). The facts point here through performance_service_id.
- `SERVICE_ID` VARCHAR — Service id in the app (performance_services.id).
- `SPORT_ID` VARCHAR — Sport the service belongs to, as the app id (dim_performance_sports.sport_id, not sport_sk). No match when the sport is missing from dim_performance_sports.
- `NAME` VARCHAR — Service name shown in the member app.
- `IS_ACTIVE` BOOLEAN — Whether the service is offered to members. Sessions of an inactive service are hidden in the app.
- `CREATED_AT` TIMESTAMP_TZ — When the service was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the service was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the service was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_PERFORMANCE_SPORTS — 4 rows

One row per Performance+ sport or personal-training line members can book, for example Tennis PT or Yoga. Built from the app's sports (staging performance_sports). The facts join on performance_sport_id = sport_sk, while dim_performance_services links by the app id (sport_id), not by sport_sk. The load skips test, inactive and deleted sports, so a sport that was never live when the model ran is missing: its services, sessions and wallet payments find no sport, and fact_performance_bookings leaves out its booked sessions. For the same reason is_active, is_testing and deleted_at are not updated after a sport is switched off. Not the academy sports dimension (dim_sports): names can overlap but keys do not. Build: incremental merge on sport_sk, re-reading only live sports created or changed since the last run; a full refresh would load test and inactive sports too.

- `SPORT_SK` VARCHAR — Key of the sport in the warehouse (hash of the app sport id). The facts point here through performance_sport_id.
- `SPORT_ID` VARCHAR — Sport id in the app (performance_sports.id). dim_performance_services.sport_id joins here.
- `NAME` VARCHAR — Sport name shown in the member app, e.g. Tennis PT.
- `ODOO_PRODUCT_ID` VARCHAR — Odoo product the sport's bookings are posted against. Values such as 0 or 00000 are placeholders, not real products.
- `MERCHANT_USERNAME` VARCHAR — Wallet merchant account (Paymob Sync username) that receives the sport's payments. fact_performance_transactions uses it to give a sport to wallet payments with no app booking; when several sports share one account, the newest sport gets them.
- `SETTINGS` VARIANT — Booking and cancellation rules as JSON, probably stored as text (use PARSE_JSON): cancel_hours, percentage_cancellation_fees and fixed_cancellation_fees (refund rule), threshold, days_book_advance and min_age_book.
- `IS_ACTIVE` BOOLEAN — Whether the sport was open for booking when last loaded. Not updated once the sport is switched off, because inactive sports are skipped.
- `IS_TESTING` BOOLEAN — True for a test sport (only staff and test members see it). The load skips test sports.
- `CREATED_AT` TIMESTAMP_TZ — When the sport was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the sport was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the sport was deleted in the app (soft delete). The load skips deleted sports, so this stays empty here even after a sport is deleted.

### DIM_PERFORMANCE_SPORTS_SESSIONS — 744 rows

One row per bookable Performance+ time slot, for example a one-hour Tennis PT slot with a given trainer on a Sunday at 17:00. Built from the app's session calendar (staging performance_sports_sessions), which is generated weeks ahead from schedule templates, so future slots are included. Slots cancelled by staff stay with is_active = false and slots removed when a template changed are soft-deleted (deleted_at set); for the real offered calendar keep deleted_at IS NULL and is_active = true. Its main use is to add deleted_at to fact_performance_sports_sessions (join sport_session_id = sport_session_sk), which has no deleted flag. Take capacity figures from the fact: used_capacity here can lag behind the app. Build: incremental merge on sport_session_sk; slots created or changed since the last run are re-read.

- `SPORT_SESSION_SK` VARCHAR — Key of the slot in the warehouse (hash of the app session id). fact_performance_sports_sessions.sport_session_id (and its id) hold the same value.
- `SPORT_SESSION_ID` VARCHAR — Session id in the app (performance_sports_sessions.id).
- `SESSION_DATE` DATE — Date of the slot (club local date). Empty only on some deleted slots; deleted slots can also carry implausible dates.
- `START_TIME` TIME — Time the slot starts (club local time).
- `END_TIME` TIME — Time the slot ends (club local time).
- `USED_CAPACITY` INT — Places taken according to the app's counter (+1 per booking, -1 per cancellation). It drifts from the real bookings, can be negative or above capacity, and can lag here behind the app; use fact_performance_sports_sessions.used_capacity instead.
- `CAPACITY` INT — Maximum number of members who can book the slot.
- `IS_ACTIVE` BOOLEAN — False when staff cancelled the slot; all its bookings were then cancelled and refunded.
- `CREATED_AT` TIMESTAMP_TZ — When the slot was generated in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the slot was last changed in the app (booking, cancellation or capacity change). Empty if never changed.
- `DELETED_AT` TIMESTAMP_TZ — When the slot was deleted in the app (soft delete), usually because its template's schedule changed; the row stays here. Some deleted slots still have live bookings. Empty = not deleted.
<!-- CATALOG:END -->
