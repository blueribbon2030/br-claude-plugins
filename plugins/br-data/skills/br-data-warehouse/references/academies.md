# Academies

Sports academy subscriptions: who subscribed to which academy, program and sport, what they paid, assessments, waiting lists, churn and retention. Behind the Academies pages of the Sports dashboard.

An academy sells programs; a program runs in seasons; a season has groups (the bookable unit). A member subscribes through a plan (`DIM_SUBSCRIPTION_PLANS`) and pays from the wallet. Multi-sport academies (TRAX Athletes, TRAX Rotation, TRAX Skills) sell several sports under one academy, so the sport comes from `DIM_SPORTS` on the `_SPORTS` facts, not from the academy name.

## Which table answers what

| Question | Table | Grain |
|---|---|---|
| Revenue and refunds, by sport / academy / month | `FACT_ACADEMIES_TRANSACTIONS_SPORTS` | wallet transaction × sport × plan month |
| Subscribers, athletes, bookings, by sport / academy / program | `FACT_ACADEMIES_BOOKINGS_SPORTS` | booking × sport × plan month |
| One row per subscription, when sport does not matter (churn, cohorts, new vs renewal) | `FACT_ACADEMIES_BOOKINGS` | one booking |
| One row per wallet payment, when sport does not matter | `FACT_ACADEMIES_TRANSACTIONS` | one wallet transaction |
| Level assessments booked and their status | `FACT_ACADEMIES_ASSESSMENTS` | one booked assessment |
| Waiting-list demand | `FACT_ACADEMIES_WAITING_REQUESTS` | one waiting request |

The `_SPORTS` tables are fan-outs of their parents: a booking in a two-sport program is two rows, and a multi-month plan repeats per month. Sum only `PERIOD_ALLOCATED_AMOUNT` (transactions) or `PERIOD_ALLOCATED_TOTAL` (bookings), and count `DISTINCT ID` / `DISTINCT BOOKED_FOR`.

## Join map

```
bookings / transactions (and their _SPORTS copies)
  .ACADEMY_ID            -> DIM_ACADEMIES.ACADEMY_SK
  .PROGRAM_ID            -> DIM_PROGRAMS.PROGRAM_SK
  .PROGRAM_TYPE_ID       -> DIM_PROGRAMS_TYPES.PROGRAM_TYPE_SK
  .SEASON_ID             -> DIM_SEASONS.SEASON_SK
  .GROUP_ID              -> DIM_GROUPS.GROUP_SK
  .SUBSCRIPTION_PLAN_ID  -> DIM_SUBSCRIPTION_PLANS.PLAN_SK
  .TRAINER_ID            -> DIM_TRAINERS.TRAINER_SK          (bookings only)
  .BOOKED_FOR / .BOOKED_BY -> DIM_MEMBERS.MEMBER_SK          (athlete / payer)
  .SPORT_ID              -> DIM_SPORTS.SPORT_SK              (_SPORTS tables only)
  .TRANSACTION_ID        links a booking to its wallet transaction
  .JOINING_DATE, .EXPIRY_DATE, .CUT_OFF_DATE, .TRANSACTION_CREATED_AT -> DIM_DATE.DATE_KEY

FACT_ACADEMIES_ASSESSMENTS
  .ACADEMY_ID -> DIM_ACADEMIES;  .BOOKED_FOR -> DIM_MEMBERS;  .ASSESSED_BY -> DIM_TRAINERS.TRAINER_SK
  .STATUS_ID  -> DIM_ASSESSMENTS_STATUS (1 accepted, 2 cancelled, 3 pending);  .ASSESSMENT_DATE -> DIM_DATE.DATE_KEY
FACT_ACADEMIES_WAITING_REQUESTS
  .JOINED_FOR / .JOINED_BY -> DIM_MEMBERS;  .ACADEMY_ID / .PROGRAM_ID / .SEASON_ID / .GROUP_ID as above
  .REQUEST_CREATED_AT -> DIM_DATE.DATE_KEY
```

Two dates matter and the dashboard uses each for a different purpose: **revenue is dated by `TRANSACTION_CREATED_AT`** (when the money moved), **subscribers and bookings by `JOINING_DATE`** (when the subscription starts).

Both date bases (house rule Two date bases): the four booking and transaction facts all carry `JOINING_DATE` and `TRANSACTION_CREATED_AT`, so every metric has two values.

## Metrics

Aliases: `ts` = `FACT_ACADEMIES_TRANSACTIONS_SPORTS`, `bs` = `FACT_ACADEMIES_BOOKINGS_SPORTS`, `b` = `FACT_ACADEMIES_BOOKINGS`, `a` = `FACT_ACADEMIES_ASSESSMENTS`. Purchase = type 1, refund = type 2, `ok` = status 1.

| Metric | Definition | SQL expression |
|---|---|---|
| Revenue | Successful academy purchases, allocated to sport | `SUM(ts.PERIOD_ALLOCATED_AMOUNT)` where purchase and ok |
| Academy Refund | Successful academy refunds | `SUM(ts.PERIOD_ALLOCATED_AMOUNT)` where refund and ok |
| Net Academies Revenue | Revenue minus Academy Refund, by `TRANSACTION_CREATED_AT` | `SUM(IFF(ts.TRANSACTION_TYPE_ID = 1, ts.PERIOD_ALLOCATED_AMOUNT, -ts.PERIOD_ALLOCATED_AMOUNT))` where type in (1, 2) and ok |
| Net Academies Revenue YTD | Net Academies Revenue from 1 January to the period end | same, over the year-to-date range |
| Unique Subscribers | Distinct athletes with a successful purchase, by `JOINING_DATE` | `COUNT(DISTINCT bs.BOOKED_FOR)` where purchase and ok |
| Number of Bookings | Distinct successful subscriptions, by `JOINING_DATE` | `COUNT(DISTINCT bs.ID)` where purchase and ok |
| Number of Athletes | Athletes counted once per academy per month, then added up | `COUNT(DISTINCT bs.BOOKED_FOR, bs.ACADEMY_ID, month)` where purchase and ok |
| Unique Refund Subscribers | Distinct athletes with a successful refund | `COUNT(DISTINCT bs.BOOKED_FOR)` where refund and ok |
| Total Purchase Subscribers | Successful subscription rows (not distinct), by `JOINING_DATE` | `COUNT(b.BOOKED_FOR)` where purchase and ok |
| Total Assessments | Assessments accepted or pending, by `ASSESSMENT_DATE` | `COUNT(DISTINCT a.ID)` where `a.STATUS_ID IN (1, 3)` |
| Kids With Academy | Athletes aged 14 or under | `COUNT(DISTINCT b.BOOKED_FOR)` joined to `DIM_MEMBERS` where `AGE <= 14` |
| Customer Type: New / Renewals | A successful subscription is a renewal when the same athlete has an earlier-joining successful subscription at the same academy; otherwise new | see query below |
| Net Revenue First … Fifth Week | Net Academies Revenue within a week-of-month bucket | add `LEAST(CEIL(d.DAY_OF_MONTH / 7.0), 5) = n` |

The Owest dashboard adds `>= 20260125` on the metric's date to every row of this table (see conventions, Tenant differences).

## Reference queries

Net revenue by month and sport:

```sql
SELECT d.YEAR, d.MONTH, s.SPORT_NAME,
       SUM(IFF(ts.TRANSACTION_TYPE_ID = 1, ts.PERIOD_ALLOCATED_AMOUNT, 0))  AS revenue,
       SUM(IFF(ts.TRANSACTION_TYPE_ID = 2, ts.PERIOD_ALLOCATED_AMOUNT, 0))  AS academy_refund,
       SUM(IFF(ts.TRANSACTION_TYPE_ID = 1, ts.PERIOD_ALLOCATED_AMOUNT, -ts.PERIOD_ALLOCATED_AMOUNT)) AS net_academies_revenue
FROM DATA_WAREHOUSE.FACT_ACADEMIES_TRANSACTIONS_SPORTS ts
JOIN DATA_WAREHOUSE.DIM_DATE d        ON d.DATE_KEY = ts.TRANSACTION_CREATED_AT
LEFT JOIN DATA_WAREHOUSE.DIM_SPORTS s ON s.SPORT_SK = ts.SPORT_ID
WHERE ts.TRANSACTION_STATUS_ID = 1 AND ts.TRANSACTION_TYPE_ID IN (1, 2)
  AND ts.TRANSACTION_CREATED_AT >= 20260125
GROUP BY d.YEAR, d.MONTH, s.SPORT_NAME
ORDER BY d.YEAR, d.MONTH, net_academies_revenue DESC;
```

Subscribers and bookings by joining month and academy:

```sql
SELECT d.YEAR, d.MONTH, TRIM(ac.NAME) AS academy,
       COUNT(DISTINCT bs.BOOKED_FOR) AS unique_subscribers,
       COUNT(DISTINCT bs.ID)         AS number_of_bookings
FROM DATA_WAREHOUSE.FACT_ACADEMIES_BOOKINGS_SPORTS bs
JOIN DATA_WAREHOUSE.DIM_DATE d            ON d.DATE_KEY = bs.JOINING_DATE
LEFT JOIN DATA_WAREHOUSE.DIM_ACADEMIES ac ON ac.ACADEMY_SK = bs.ACADEMY_ID
WHERE bs.TRANSACTION_TYPE_ID = 1 AND bs.TRANSACTION_STATUS_ID = 1
  AND bs.JOINING_DATE >= 20260125
GROUP BY d.YEAR, d.MONTH, TRIM(ac.NAME)
ORDER BY d.YEAR, d.MONTH, unique_subscribers DESC;
```

New vs renewal subscriptions by joining month:

```sql
WITH subs AS (
    SELECT b.ID, b.BOOKED_FOR, b.ACADEMY_ID, b.JOINING_DATE,
           MIN(b.JOINING_DATE) OVER (PARTITION BY b.BOOKED_FOR, b.ACADEMY_ID) AS first_joining_date
    FROM DATA_WAREHOUSE.FACT_ACADEMIES_BOOKINGS b
    WHERE b.TRANSACTION_STATUS_ID = 1
)
SELECT d.YEAR, d.MONTH,
       IFF(s.JOINING_DATE > s.first_joining_date, 'Renewals', 'New') AS customer_type,
       COUNT(*) AS subscriptions
FROM subs s
JOIN DATA_WAREHOUSE.DIM_DATE d ON d.DATE_KEY = s.JOINING_DATE
GROUP BY d.YEAR, d.MONTH, customer_type
ORDER BY d.YEAR, d.MONTH, customer_type;
```

## Churn, retention and multi-sport definitions

Power BI calculates these as in-model tables; rebuild them from `FACT_ACADEMIES_BOOKINGS` (or `_BOOKINGS_SPORTS` for sport-level work). All three keep successful purchases only and drop test members and test academies.

- **Segment.** The academy name, except TRAX Athletes, which is split by program type: `'TRAX Athletes - ' || DIM_PROGRAMS_TYPES.NAME`.
- **Active month.** A member is active in a segment in the month of a subscription's `JOINING_DATE`.
- **Churn event.** An active month followed by two or more silent months in the same segment. For a member's latest active month, silence is measured up to the latest month in the data. The event is dated "churned as of" last active month + 3 months.
- **Reactivated.** A churn event with a later active month in the same segment. Reactivation Rate = reactivated events / churn events.
- **One-month athlete.** Exactly one active month, and it is not the latest data month.
- **Retention cohort.** Cohort = a member's first active month in a segment. Retention at month N = distinct members of the cohort active N months after it / cohort size.
- **Sport combination.** Per member and joining month, the set of sports with a successful purchase that was not later refunded (same member, academy, sport). Covers the Padel, Football, Swimming, Basketball and Squash academies, excludes TRAX Skills and TRAX Rotation, and labels each row TRAX Athletes or Non-TRAX. "% subscribers with 1 / 2 / 3+ sports" is member-months with that many sports over all member-months of the segment.

Churn events by segment and last active month:

```sql
WITH active AS (
    SELECT DISTINCT b.BOOKED_FOR AS member_sk,
           IFF(TRIM(ac.NAME) ILIKE 'TRAX Athletes', 'TRAX Athletes - ' || COALESCE(pt.NAME, ''), TRIM(ac.NAME)) AS segment,
           DATE_TRUNC('month', TO_DATE(b.JOINING_DATE::varchar, 'YYYYMMDD')) AS active_month
    FROM DATA_WAREHOUSE.FACT_ACADEMIES_BOOKINGS b
    LEFT JOIN DATA_WAREHOUSE.DIM_MEMBERS m         ON m.MEMBER_SK = b.BOOKED_FOR
    LEFT JOIN DATA_WAREHOUSE.DIM_ACADEMIES ac      ON ac.ACADEMY_SK = b.ACADEMY_ID
    LEFT JOIN DATA_WAREHOUSE.DIM_PROGRAMS_TYPES pt ON pt.PROGRAM_TYPE_SK = b.PROGRAM_TYPE_ID
    WHERE b.TRANSACTION_TYPE_ID = 1 AND b.TRANSACTION_STATUS_ID = 1
      AND COALESCE(m.IS_TESTING, FALSE) = FALSE
      AND COALESCE(ac.IS_TESTING, FALSE) = FALSE
), gaps AS (
    SELECT member_sk, segment, active_month,
           LEAD(active_month) OVER (PARTITION BY member_sk, segment ORDER BY active_month) AS next_active_month,
           MAX(active_month) OVER () AS max_data_month
    FROM active
)
SELECT segment, active_month AS last_active_month,
       COUNT(*)                 AS churned_count,
       COUNT(next_active_month) AS reactivated_count
FROM gaps
WHERE IFF(next_active_month IS NULL,
          DATEDIFF(month, active_month, max_data_month),
          DATEDIFF(month, active_month, next_active_month) - 1) >= 2
GROUP BY segment, active_month
ORDER BY active_month, segment;
```

## Traps

- **`DIM_SPORTS` is the academies' sport list**, derived in dbt from program and academy names; it includes an `'Unknown'` row for bookings whose sport could not be resolved. Personal-training sports are a different table, `DIM_PERFORMANCE_SPORTS`.
- **`DIM_SUBSCRIPTION_PLANS` holds academy plans** (key `PLAN_SK`). Gym plans are `DIM_GYM_SUBSCRIPTION_PLANS`.
- **Bookings and transactions are different populations.** A booking is a subscription; a wallet transaction is a payment. Count subscribers on bookings and money on transactions; their row counts do not match.
- **`SPORT_WEIGHT`** splits a multi-sport booking (1/n by default). To count subscribers as fractions per sport, sum it on `PERIOD_INDEX = 1` rows only.
- **Academy names carry trailing spaces** (`'TRAX Rotation '`); wrap in `TRIM()` before comparing or grouping.
- **Capacity.** `DIM_GROUPS` and `DIM_ASSESSMENTS_SLOTS` carry capacity and used-capacity columns as current state, not history.

<!-- CATALOG:START (generated by scripts/build.py from the dbt yml; edit the yml, not this block) -->
## Table catalog

Schema `DATA_WAREHOUSE`. Row counts are a OWEST_PRODUCTION snapshot (2026-10-11): use them to spot empty tables, not as facts. `[PII]` marks personal data.

### FACT_ACADEMIES_ASSESSMENTS — 447 rows

One row per member booked into an assessment slot, for example a child booked for a swimming level check; assessments are free, so the table holds no money. Built from the app's academies_booked_assessments, with the slot's date and academy taken from dim_assessments_slots and the status mapped to dim_assessments_status. Count assessments as the dashboard does with COUNT(DISTINCT id) where status_id IN (1, 3) (accepted or pending), dated by assessment_date. Status is not kept up to date after the assessment, so pending mostly means booked with no recorded outcome rather than still waiting; the outcome is recorded as a program unlock, which is not in the warehouse. Bookings deleted in the app are not filtered out, and is_cancelled flags a cancelled slot, not a member's own cancellation (that is status_id = 2). Build: incremental merge on id that re-reads bookings whose booking or slot changed since the last run.

- `ID` VARCHAR — Row key; hash of the app's assessment booking id. One row per booked assessment.
- `BOOKED_BY` VARCHAR — Member who made the booking, often a parent (dim_members.member_sk).
- `BOOKED_FOR` VARCHAR — Member being assessed, often the child (dim_members.member_sk). Count assessed members on this column.
- `ACADEMY_ID` VARCHAR — Academy holding the assessment, taken from the slot (dim_academies.academy_sk). Empty when the slot's academy is not in dim_academies (test or deleted academy).
- `ASSESSED_BY` VARCHAR — Not filled today: the app does not record the assessing trainer on the booking (dim_trainers.trainer_sk). The slot's trainer is not carried into the warehouse.
- `STATUS_ID` INT — Booking status (dim_assessments_status.status_sk): 1 accepted (passed), 2 cancelled, 3 pending. Pending stays after the assessment when no result is set, so it mostly means booked.
- `IS_CANCELLED` INT — 1 when staff cancelled the slot (its bookings are cancelled with it), else 0. A member's own cancellation shows only in status_id = 2.
- `ASSESSMENT_CREATED_AT` INT — Day the assessment was booked (YYYYMMDD; dim_date.date_key).
- `ASSESSMENT_DATE` INT — Day of the assessment slot (YYYYMMDD; dim_date.date_key). The dashboard dates assessments by this column.
- `CREATED_AT` TIMESTAMP_TZ — When the assessment was booked in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the booking was last changed in the app, e.g. cancelled or status set. Empty if never changed.

### FACT_ACADEMIES_BOOKINGS — 1,334 rows

One row per academy subscription a member bought for a group, for example one month of Swimming for a child; a renewal is a new row. Built from the app's academies_bookings joined to its app payment (transactions), the group → season → program → academy hierarchy, the plan, both members and the coach of the group's weekly sessions; a booking missing any of these links is left out of the table. For running subscriptions filter transaction_type_id = 1 (not cancelled) and transaction_status_id = 1 (payment succeeded): a cancelled booking keeps its successful payment status, and its refund is a separate row in fact_academies_transactions. Count subscribers with COUNT(DISTINCT booked_for) and bookings with COUNT(*), dated by joining_date; total is summable (one row per booking), but revenue reports take money from the transactions facts. Use this table when sport does not matter (churn, cohorts, new vs renewal) and fact_academies_bookings_sports for counts by sport. Build: incremental merge on id that re-reads bookings whose booking or payment changed since the last run.

- `ID` VARCHAR — Row key; hash of the app payment id (transactions.id) that paid for the booking. One row per booking.
- `TRANSACTION_ID` VARCHAR — Wallet transaction id (Paymob Sync) of the booking's payment; matches fact_academies_transactions.transaction_id. Empty when no money reached the wallet: every failed payment and some successful bookings, probably free ones (not confirmed).
- `BRANCH_ID` INT — Club branch of the payment (dim_branches.branch_sk).
- `TRANSACTION_TYPE_ID` INT — Booking state, despite the name: 1 = active (not cancelled), 2 = cancelled. It is not the wallet transaction type, so 2 does not mean refund; the refund is a separate row in fact_academies_transactions.
- `TRANSACTION_STATUS_ID` INT — Result of the booking's payment (dim_transactions_status.status_sk): 1 success, 2 failed. Exclude failed bookings from subscriber and revenue numbers. A cancelled booking keeps status 1.
- `PAYMENT_METHOD_ID` INT — How the booking was paid (dim_payments_method.payment_method_sk): 1 wallet in practice.
- `PAYMENT_MEDIUM_ID` INT — Where the booking was paid (dim_payments_medium.payment_medium_sk): 1 app (by the member) or 4 admin_panel (by staff).
- `MODULE_ID` INT — Service of the payment (dim_modules.module_sk). Always 2 = academies.
- `BOOKED_BY` VARCHAR — Member who made and paid for the booking, often a parent (dim_members.member_sk).
- `BOOKED_FOR` VARCHAR — Member who attends the academy, often the child (dim_members.member_sk). Count subscribers and athletes on this column.
- `ACADEMY_ID` VARCHAR — Academy of the booked group (dim_academies.academy_sk).
- `TRAINER_ID` VARCHAR — Coach of the group's weekly sessions (dim_trainers.trainer_sk). When the group's sessions have different coaches, one of them is picked arbitrarily.
- `PROGRAM_ID` VARCHAR — Program of the booked group (dim_programs.program_sk).
- `SEASON_ID` VARCHAR — Season of the booked group (dim_seasons.season_sk).
- `GROUP_ID` VARCHAR — Group (class) booked (dim_groups.group_sk).
- `SUBSCRIPTION_PLAN_ID` VARCHAR — Plan bought: its length and price (dim_subscription_plans.plan_sk).
- `PROGRAM_TYPE_ID` VARCHAR — Type or sport category of the program (dim_programs_types.program_type_sk). Often empty: most programs have no type, and some clubs use none.
- `JOINING_DATE` INT — First day the member can attend (YYYYMMDD; dim_date.date_key): the 1st of the month, or the booking day for a mid-month joiner (who pays a reduced price). Subscribers and bookings are dated by this column.
- `EXPIRY_DATE` INT — Last day covered by the booking (YYYYMMDD; dim_date.date_key): start + plan length - 1 day, capped at the season end.
- `CUT_OFF_DATE` INT — Day the member's place in the group is released if the booking is not renewed (YYYYMMDD; dim_date.date_key). Usually 7 days after expiry_date (the renewal grace period).
- `DISCOUNT` NUMBER — Discount taken off the price. Stored with either sign, so use ABS(discount) for the discount amount (total = price after pro-rata - ABS(discount)); do not SUM it raw.
- `TOTAL` NUMBER — Amount charged for the booking after the mid-month pro-rata reduction and the discount; equals its payment's total. Safe to SUM (one row per booking). 0 for free bookings; rarely negative (meaning not confirmed).
- `TRANSACTION_CREATED_AT` INT — Day the booking's payment was made (YYYYMMDD; dim_date.date_key). Use it to date booking value by payment day.
- `CREATED_AT` TIMESTAMP_TZ — When the booking was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the booking was last changed in the app, e.g. cancelled. Empty if never edited.

### FACT_ACADEMIES_BOOKINGS_SPORTS — 1,573 rows

One row per booking per sport per plan month: a one-month booking in a single-sport program is one row, and a 6-month booking in a two-sport program is 12 rows. Built from fact_academies_bookings: the sport comes from the program type, else the academy name, else Unknown, and a program naming two or more sports (or matching an academies_sport_weights rule) fans out to one row per sport; an active (not cancelled) booking on a months-type plan also fans out to one row per plan month. Filter transaction_type_id = 1 and transaction_status_id = 1 as on the parent, count bookings with COUNT(DISTINCT id) and athletes with COUNT(DISTINCT booked_for), or fractional subscribers with SUM(CASE WHEN period_index = 1 THEN sport_weight ELSE 0 END); a bare SUM(sport_weight) or COUNT(*) overstates by the plan duration. WARNING: period_allocated_total is the ONLY summable money column; total, allocated_total and discount repeat across rows and double count if summed. Group by joining_date for bookings and by period_start_date for value recognised in the month the plan covers. WARNING: period_count comes from the plan length, so a plan with a placeholder or open-ended length (thousands of months) explodes into thousands of rows per booking with period dates far beyond dim_date; exclude or cap such plans when reporting by period. Build: incremental delete+insert on the parent id with a three-day lookback, replacing every sport and period row of a re-read booking so a late sport reclassification drops the stale Unknown row; (id, sport_id, period_index) stays unique.

- `ID` VARCHAR — Parent booking key (fact_academies_bookings.id). NOT unique here: repeated once per sport and once per plan month, so count bookings with COUNT(DISTINCT id).
- `TRANSACTION_ID` VARCHAR — Wallet transaction id (Paymob Sync) of the booking's payment; matches fact_academies_transactions.transaction_id. Empty when no money reached the wallet. Repeated on every row of the booking.
- `BRANCH_ID` INT — Club branch of the payment (dim_branches.branch_sk).
- `TRANSACTION_TYPE_ID` INT — Booking state, despite the name: 1 = active (not cancelled), 2 = cancelled. Not the wallet transaction type, so 2 does not mean refund.
- `TRANSACTION_STATUS_ID` INT — Result of the booking's payment (dim_transactions_status.status_sk): 1 success, 2 failed. Exclude failed bookings; a cancelled booking keeps status 1.
- `PAYMENT_METHOD_ID` INT — How the booking was paid (dim_payments_method.payment_method_sk): 1 wallet in practice.
- `PAYMENT_MEDIUM_ID` INT — Where the booking was paid (dim_payments_medium.payment_medium_sk): 1 app (by the member) or 4 admin_panel (by staff).
- `MODULE_ID` INT — Service of the payment (dim_modules.module_sk). Always 2 = academies.
- `BOOKED_BY` VARCHAR — Member who made and paid for the booking, often a parent (dim_members.member_sk).
- `BOOKED_FOR` VARCHAR — Member who attends the academy, often the child (dim_members.member_sk). Count athletes with COUNT(DISTINCT booked_for).
- `ACADEMY_ID` VARCHAR — Academy of the booked group (dim_academies.academy_sk). A multi-sport academy's bookings are split by sport_id, not by academy.
- `TRAINER_ID` VARCHAR — Coach of the group's weekly sessions (dim_trainers.trainer_sk); one is picked arbitrarily when the sessions have different coaches.
- `PROGRAM_ID` VARCHAR — Program of the booked group (dim_programs.program_sk).
- `SEASON_ID` VARCHAR — Season of the booked group (dim_seasons.season_sk).
- `GROUP_ID` VARCHAR — Group (class) booked (dim_groups.group_sk).
- `SUBSCRIPTION_PLAN_ID` VARCHAR — Plan bought (dim_subscription_plans.plan_sk). Its duration_type and duration_amount decide the number of period rows.
- `PROGRAM_TYPE_ID` VARCHAR — Type or sport category of the program (dim_programs_types.program_type_sk). Often empty; when set, it decides the sport before the academy name.
- `JOINING_DATE` INT — First day the member can attend (YYYYMMDD; dim_date.date_key). Subscribers and bookings are dated by this column.
- `EXPIRY_DATE` INT — Last day covered by the booking (YYYYMMDD; dim_date.date_key): start + plan length - 1 day, capped at the season end.
- `CUT_OFF_DATE` INT — Day the member's place is released if the booking is not renewed (YYYYMMDD; dim_date.date_key), usually 7 days after expiry_date.
- `DISCOUNT` NUMBER — Discount on the whole booking, stored with either sign (use ABS). Repeated on every sport and period row: do NOT sum it here.
- `TRANSACTION_CREATED_AT` INT — Day the booking's payment was made (YYYYMMDD; dim_date.date_key). Same on every period row.
- `CREATED_AT` TIMESTAMP_TZ — When the booking was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the booking was last changed in the app, e.g. cancelled. Empty if never edited.
- `SPORT_ID` VARCHAR — Sport this row counts towards (dim_sports.sport_sk): the program type's sport, else the academy name's sport, else Unknown. A program naming two or more sports gets one row per sport, and an academies_sport_weights rule can set an uneven split.
- `SPORT_WEIGHT` NUMBER — This sport's share of the booking: 1/n for a program covering n sports, or the seed's uneven split (e.g. 2/3 and 1/3); 1 for a single-sport booking. Sums to 1 per booking only within one period, so sum it on period_index = 1 rows.
- `TOTAL` NUMBER — Full booking amount from the parent fact, repeated on every sport and period row. Do NOT sum here: it double counts across sports and periods. Use period_allocated_total.
- `ALLOCATED_TOTAL` NUMBER — This sport's share of the whole booking (total x sport_weight), repeated on every period row. Do NOT sum: it double counts by period_count. Use period_allocated_total.
- `PERIOD_INDEX` INT — Plan month of this row, counting from 1. Always 1 when the booking is not split by month (days or weeks plan, one-month plan, cancelled booking).
- `PERIOD_COUNT` INT — Number of plan months the booking is split into: the plan's duration_amount for an active booking on a months-type plan, else 1. Taken from the plan, not the joining-expiry span, so a freeze-extended booking gets a longer last period, not an extra row. Can be huge (thousands) for a plan with a placeholder or open-ended length.
- `PERIOD_START_DATE` INT — First day of this period (YYYYMMDD; dim_date.date_key): the joining date for period 1, the 1st of the month for later periods. Group by it for value recognised by month; very long plans produce dates beyond dim_date's range.
- `PERIOD_END_DATE` INT — Last day of this period (YYYYMMDD; dim_date.date_key): the calendar month end, except the last period, which runs to expiry_date when that is later. An unsplit row runs to expiry_date.
- `PERIOD_ALLOCATED_TOTAL` NUMBER — This sport's share of this period's value: the ONLY summable money column here, summing back to the parent total. Periods 2..N each carry the plan price (discounted price when set) / duration and period 1 the rest, so a mid-month joiner shows a partial first month; when that rate would exceed what was charged, the total is split evenly instead.

### FACT_ACADEMIES_TRANSACTIONS — 1,319 rows

One row per wallet movement at an academy merchant: a member paying for an academy booking (purchase) or money returned for a cancelled booking (refund), for example a monthly swimming fee paid from the wallet. Built from the wallet provider's ledger (Paymob Sync, staging sync_transactions) limited to a fixed list of academy merchant names and without settlements, enriched from the app payment (branch, method, medium, module), the booking it paid or, for a refund, the cancelled booking, and that booking's group, season, program, academy and plan. Revenue is SUM(amount) with transaction_type_id = 1 and transaction_status_id = 1; refunds are type 2 with a positive amount, so net revenue subtracts them, and money is dated by transaction_created_at. Failed attempts stay in the table (status 2), and the wallet status is the one first loaded. Rows with no linked booking (empty program and plan) are still payments, and module_id other than 2 marks a payment for another service at a shared merchant. An academy whose wallet merchant is not on the model's list is missing entirely, so check a new academy against fact_academies_bookings; for revenue by sport or by the month the plan covers use fact_academies_transactions_sports. Build: incremental merge on id that re-reads the last three days of wallet transactions (and changed bookings) each run, so late-arriving app data fills in.

- `ID` VARCHAR — Row key; hash of the wallet transaction id. One row per wallet transaction.
- `TRANSACTION_ID` VARCHAR — Wallet transaction id in Paymob Sync (sync_transactions.id). fact_academies_bookings.transaction_id points here.
- `BRANCH_ID` INT — Club branch of the app payment (dim_branches.branch_sk). Empty when the wallet transaction has no app payment, e.g. one made outside the app.
- `TRANSACTION_TYPE_ID` INT — Wallet transaction type (dim_transactions_types.type_sk): 1 purchase (a booking payment), 2 refund (money back for a cancelled booking). Add type 1 and subtract type 2 for net revenue.
- `TRANSACTION_STATUS_ID` INT — Result in the wallet (dim_transactions_status.status_sk): 1 success, 2 failed. Only success moved money; the status is the one first loaded and is not updated later.
- `MERCHANT_ID` INT — Wallet merchant that received the payment or paid the refund (dim_merchants.merchant_sk). Empty when the merchant name has no row in dim_merchants.
- `AMOUNT` FLOAT — Amount moved, in EGP. Always positive; the direction comes from transaction_type_id. Safe to SUM within one type and status.
- `PAYMENT_METHOD_ID` INT — How the app payment was made (dim_payments_method.payment_method_sk): 1 wallet in practice. Empty when there is no app payment.
- `PAYMENT_MEDIUM_ID` INT — Where the app payment was made (dim_payments_medium.payment_medium_sk): 1 app, 3 nfc (card or wristband tap at a POS terminal), 4 admin_panel (staff). Empty when there is no app payment.
- `MODULE_ID` INT — Service of the app payment (dim_modules.module_sk): 2 academies on nearly all rows; other values (e.g. 3 court rental, 10 POS) are other services paid to a shared merchant. Empty when there is no app payment.
- `BOOKED_BY` VARCHAR — Member who paid or was refunded (dim_members.member_sk): from the booking, else the member whose wallet badge sent or received the money.
- `BOOKED_FOR` VARCHAR — Member who attends the booking paid or refunded, often the child (dim_members.member_sk). Empty when the transaction is not linked to a booking.
- `ACADEMY_ID` VARCHAR — Academy credited (dim_academies.academy_sk): from the booked program, else the academy of the wallet merchant (the newest one when several share a merchant). Empty when neither resolves.
- `PROGRAM_ID` VARCHAR — Program of the booking paid or refunded (dim_programs.program_sk). Empty when the transaction is not linked to a booking.
- `SEASON_ID` VARCHAR — Season of the booking paid or refunded (dim_seasons.season_sk). Empty when the transaction is not linked to a booking.
- `GROUP_ID` VARCHAR — Group of the booking paid or refunded (dim_groups.group_sk). Empty when the transaction is not linked to a booking.
- `SUBSCRIPTION_PLAN_ID` VARCHAR — Plan of the booking paid or refunded (dim_subscription_plans.plan_sk). Empty when the transaction is not linked to a booking.
- `PROGRAM_TYPE_ID` VARCHAR — Type or sport category of the program (dim_programs_types.program_type_sk). Often empty: most programs have no type, and some clubs use none.
- `JOINING_DATE` INT — First day of the booking paid or refunded (YYYYMMDD; dim_date.date_key). Falls back to the transaction day when there is no linked booking, so it is never empty.
- `EXPIRY_DATE` INT — Last day covered by the booking paid or refunded (YYYYMMDD; dim_date.date_key). Empty when the transaction is not linked to a booking.
- `CUT_OFF_DATE` INT — Day the place is released if the booking is not renewed (YYYYMMDD; dim_date.date_key), usually 7 days after expiry_date. Empty when the transaction is not linked to a booking.
- `PREVIOUS_PLAN_ID` INT — Wallet transaction id (sync_transactions.id) that paid for the booking this one renews; empty for a first booking or an unlinked row. On refunds it points to the cancelled booking's predecessor or, when there is none, repeats the refund's own id, so ignore it on refunds.
- `TRANSACTION_CREATED_AT` INT — Day the wallet transaction happened (YYYYMMDD; dim_date.date_key). Revenue and refunds are dated by this column.
- `CREATED_AT` TIMESTAMP_TZ — When the wallet transaction happened (Cairo local time).
- `UPDATED_AT` TIMESTAMP_TZ — When the booking this purchase paid for was last changed in the app. Empty on refunds, on unlinked rows and for bookings never edited.

### FACT_ACADEMIES_TRANSACTIONS_SPORTS — 1,526 rows

One row per academy wallet transaction per sport per plan month: a refund, or a one-month purchase in a single-sport program, is one row, and a 6-month purchase in a two-sport program is 12 rows. Built from fact_academies_transactions with the same sport rule as fact_academies_bookings_sports (program type, else academy name, else Unknown; one row per sport for a program naming several sports or matching an academies_sport_weights rule). Only purchases (type 1) on a months-type plan fan out by month; refunds and payments with no linked booking stay one row on their own date, because a refund is one event, not a schedule. This is the table behind academy revenue by sport: Revenue = SUM(period_allocated_amount) with transaction_type_id = 1 and transaction_status_id = 1, Academy Refund the same with type 2, net = purchases minus refunds, grouped by transaction_created_at for cash received or by period_start_date for revenue recognised in the month the plan covers. WARNING: period_allocated_amount is the ONLY summable money column; amount and allocated_amount repeat across rows and double count if summed, so count transactions with COUNT(DISTINCT id). WARNING: period_count comes from the plan length, so a plan with a placeholder or open-ended length (thousands of months) explodes into thousands of rows with period dates far beyond dim_date. Build: incremental delete+insert on the parent id with a three-day lookback, replacing every sport and period row of a re-read transaction so a late sport reclassification drops the stale Unknown row; (id, sport_id, period_index) stays unique.

- `ID` VARCHAR — Parent transaction key (fact_academies_transactions.id). NOT unique here: repeated once per sport and once per plan month, so count transactions with COUNT(DISTINCT id).
- `TRANSACTION_ID` VARCHAR — Wallet transaction id in Paymob Sync (sync_transactions.id). Repeated on every row of the transaction.
- `BRANCH_ID` INT — Club branch of the app payment (dim_branches.branch_sk). Empty when the wallet transaction has no app payment.
- `TRANSACTION_TYPE_ID` INT — Wallet transaction type (dim_transactions_types.type_sk): 1 purchase, 2 refund. Add type 1 and subtract type 2 for net revenue.
- `TRANSACTION_STATUS_ID` INT — Result in the wallet (dim_transactions_status.status_sk): 1 success, 2 failed. Only success moved money.
- `MERCHANT_ID` INT — Wallet merchant that received the payment or paid the refund (dim_merchants.merchant_sk). Empty when the merchant name has no row in dim_merchants.
- `AMOUNT` FLOAT — Full transaction amount from the parent fact (EGP, always positive), repeated on every sport and period row. Do NOT sum here: it double counts across sports and periods. Use period_allocated_amount.
- `PAYMENT_METHOD_ID` INT — How the app payment was made (dim_payments_method.payment_method_sk): 1 wallet in practice. Empty when there is no app payment.
- `PAYMENT_MEDIUM_ID` INT — Where the app payment was made (dim_payments_medium.payment_medium_sk): 1 app, 3 nfc (POS terminal tap), 4 admin_panel. Empty when there is no app payment.
- `MODULE_ID` INT — Service of the app payment (dim_modules.module_sk): 2 academies on nearly all rows; other values are other services paid to a shared merchant. Empty when there is no app payment.
- `BOOKED_BY` VARCHAR — Member who paid or was refunded (dim_members.member_sk): from the booking, else from the wallet badge.
- `BOOKED_FOR` VARCHAR — Member who attends the booking paid or refunded (dim_members.member_sk). Empty when the transaction is not linked to a booking.
- `ACADEMY_ID` VARCHAR — Academy credited (dim_academies.academy_sk): from the booked program, else the academy of the wallet merchant. Empty when neither resolves.
- `PROGRAM_ID` VARCHAR — Program of the booking paid or refunded (dim_programs.program_sk). Empty when not linked to a booking.
- `SEASON_ID` VARCHAR — Season of the booking paid or refunded (dim_seasons.season_sk). Empty when not linked to a booking.
- `GROUP_ID` VARCHAR — Group of the booking paid or refunded (dim_groups.group_sk). Empty when not linked to a booking.
- `SUBSCRIPTION_PLAN_ID` VARCHAR — Plan of the booking paid or refunded (dim_subscription_plans.plan_sk). Its duration decides the number of period rows. Empty when not linked to a booking.
- `PROGRAM_TYPE_ID` VARCHAR — Type or sport category of the program (dim_programs_types.program_type_sk). Often empty; when set, it decides the sport before the academy name.
- `JOINING_DATE` INT — First day of the booking paid or refunded (YYYYMMDD; dim_date.date_key); the transaction day when there is no linked booking.
- `EXPIRY_DATE` INT — Last day covered by the booking paid or refunded (YYYYMMDD; dim_date.date_key). Empty when not linked to a booking.
- `CUT_OFF_DATE` INT — Day the place is released if the booking is not renewed (YYYYMMDD; dim_date.date_key). Empty when not linked to a booking.
- `PREVIOUS_PLAN_ID` INT — Wallet transaction id that paid for the booking this one renews; empty for a first booking. Not meaningful on refunds (it can repeat the refund's own id).
- `TRANSACTION_CREATED_AT` INT — Day the wallet transaction happened (YYYYMMDD; dim_date.date_key). Group by it for cash received; same on every period row.
- `CREATED_AT` TIMESTAMP_TZ — When the wallet transaction happened (Cairo local time).
- `UPDATED_AT` TIMESTAMP_TZ — When the booking this purchase paid for was last changed in the app. Empty on refunds, unlinked rows and never-edited bookings.
- `SPORT_ID` VARCHAR — Sport this row counts towards (dim_sports.sport_sk): the program type's sport, else the academy name's sport, else Unknown. A program naming two or more sports gets one row per sport, and an academies_sport_weights rule can set an uneven split.
- `SPORT_WEIGHT` NUMBER — This sport's share of the transaction: 1/n for a program covering n sports, or the seed's uneven split; 1 for a single-sport transaction. Sums to 1 per transaction only within one period, so sum it on period_index = 1 rows.
- `ALLOCATED_AMOUNT` FLOAT — This sport's share of the whole transaction (amount x sport_weight), repeated on every period row. Do NOT sum: it double counts by period_count. Use period_allocated_amount.
- `PERIOD_INDEX` INT — Plan month of this row, counting from 1. Always 1 for rows that do not expand: refunds, unlinked payments, days or weeks plans, one-month plans.
- `PERIOD_COUNT` INT — Number of plan months the transaction is split into: the plan's duration_amount for a purchase on a months-type plan, else 1. Taken from the plan, not the joining-expiry span. Can be huge (thousands) for a plan with a placeholder or open-ended length.
- `PERIOD_START_DATE` INT — First day of this period (YYYYMMDD; dim_date.date_key): the joining date for period 1, the 1st of the month for later periods. Group by it for revenue recognised by month.
- `PERIOD_END_DATE` INT — Last day of this period (YYYYMMDD; dim_date.date_key): the calendar month end, except the last period, which runs to expiry_date when that is later. An unsplit row runs to expiry_date (or the joining date when there is none).
- `PERIOD_ALLOCATED_AMOUNT` NUMBER — This sport's share of this period's amount: the ONLY summable money column here, summing back to the parent amount. Periods 2..N each carry the plan price (discounted price when set) / duration and period 1 the rest; when that rate would exceed what was charged, the amount is split evenly instead.

### FACT_ACADEMIES_WAITING_REQUESTS — 75 rows

One row per request to be told when a place opens in a full academy group, for example a parent asking for a place for their child in a full swimming group. Built from the app's academies_waiting_requests, with the group's season, program and academy taken from the dimensions. When a place frees up, every waiting member of the group is notified at once (not in queue order) and notified_at is set; booking the place is a separate step in fact_academies_bookings. Measure demand with COUNT(DISTINCT joined_for) by request_created_at; notified_at empty means the member is still waiting. Requests deleted in the app are kept and cannot be told apart here, because deleted_at is not carried. Build: incremental merge on id that picks up new and changed requests each run.

- `ID` VARCHAR — Row key; hash of the app waiting request id. One row per request.
- `JOINED_BY` VARCHAR — Member who put the request in, often a parent (dim_members.member_sk).
- `JOINED_FOR` VARCHAR — Member who wants the place, often the child (dim_members.member_sk). Count waiting members on this column.
- `ACADEMY_ID` VARCHAR — Academy of the group (dim_academies.academy_sk). Empty when the academy is not in dim_academies (test or deleted academy).
- `PROGRAM_ID` VARCHAR — Program of the group (dim_programs.program_sk).
- `SEASON_ID` VARCHAR — Season of the group (dim_seasons.season_sk).
- `GROUP_ID` VARCHAR — Full group the member is waiting for (dim_groups.group_sk).
- `NOTIFIED_AT` INT — Day the app told the member a place opened in the group (YYYYMMDD; dim_date.date_key). All waiting members of a group are notified on the same day, so it is not queue order. Empty = still waiting.
- `REQUEST_CREATED_AT` INT — Day the member joined the waiting list (YYYYMMDD; dim_date.date_key).
- `CREATED_AT` TIMESTAMP_TZ — When the member joined the waiting list.
- `UPDATED_AT` TIMESTAMP_TZ — When the request last changed; in practice the moment of notification. Empty if never changed.

### DIM_ACADEMIES — 8 rows

One row per academy the club runs, for example a Swimming or Football academy: the top of the hierarchy academy → program → season → group that members book into. Built from the app's academies table (staging academies). Only academies that were live and not test when loaded are kept: test, inactive and deleted academies are skipped, so programs, assessment slots and fact rows that belong to them find no academy here. Changes to a skipped academy are skipped too, so an academy deactivated or deleted after it was loaded keeps its last live values; is_active and deleted_at here do not show the current status. Names can carry trailing spaces, so TRIM() before grouping or matching, and join facts on academy_sk (their academy_id column). Build: incremental merge on academy_sk that picks up new and changed academies each run (a full refresh would also load the test and inactive ones).

- `ACADEMY_SK` VARCHAR — Row key of the academy; hash of the app academy id. Facts point here through their academy_id column.
- `ACADEMY_ID` VARCHAR — Academy id from the app (academies.id). Not the join key for facts; dim_programs and dim_assessments_slots point here with this natural id.
- `NAME` VARCHAR — Academy name shown in the app. Can carry trailing spaces; use TRIM() before comparing or grouping.
- `ODOO_ID` VARCHAR — Id of the matching record in Odoo, typed in by staff. Often the placeholder 0; the app never reads it (meaning not confirmed).
- `MERCHANT_USERNAME` VARCHAR — Wallet merchant account (Paymob Sync) that receives this academy's payments and pays its refunds. Several academies can share one; fact_academies_transactions then credits unlinked payments to the newest of them.
- `SETTINGS` VARIANT — JSON of academy options. Holds min_age_book: the minimum age the app user must be to book or renew in this academy (0 = no limit).
- `IS_ACTIVE` BOOLEAN — Whether the academy was live in the app when last loaded. Always true here, because inactive academies are skipped on load.
- `IS_TESTING` BOOLEAN — True for a test academy, visible only to testing accounts. Always false here, because test academies are skipped on load.
- `CREATED_AT` TIMESTAMP_TZ — When the academy was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the academy was last changed in the app. Used to pick up changes on each run.
- `DELETED_AT` TIMESTAMP_TZ — When the academy was deleted in the app (soft delete). Always empty here: deleted academies are skipped, and a delete after loading is not carried over.

### DIM_ASSESSMENTS_SLOTS — 5,083 rows

One row per time slot staff open for free level assessments, for example a Saturday 10:00-10:30 swimming assessment for ages 6-9; members book a place in a slot (fact_academies_assessments). Despite the column names, assessment_sk and assessment_id identify the slot, not a booked assessment. Built from the app's academies_assessments_slots table, copied as-is: cancelled, inactive, past and deleted slots stay. fact_academies_assessments takes each booking's date and academy from here; filter is_cancelled = false for slots that took place. academy_id holds the app's academy id (join dim_academies.academy_id), and slots of academies missing from dim_academies (test or deleted) find no match. Capacity columns are the current state, not history. Build: incremental merge on assessment_sk that picks up new and changed slots each run.

- `ASSESSMENT_SK` VARCHAR — Row key of the slot; hash of the app slot id. Despite the name it identifies a slot, not a booked assessment.
- `ASSESSMENT_ID` VARCHAR — Slot id from the app (academies_assessments_slots.id).
- `ACADEMY_ID` VARCHAR — Academy holding the assessment, as the app's academy id (dim_academies.academy_id, not academy_sk). Slots of test or deleted academies find no match.
- `ASSESSMENT_DATE` DATE — Day of the assessment.
- `START_TIME` TIME — Start time of the slot (club local time).
- `END_TIME` TIME — End time of the slot (club local time).
- `AGE_RESTRICTION_TYPE` VARCHAR — How age is checked: age (min_age / max_age in years) or date (birth-date range). In practice always age.
- `MIN_AGE` INT — Youngest age in years allowed to book the slot.
- `MAX_AGE` INT — Oldest age in years allowed to book the slot.
- `MIN_BIRTH_DATE` DATE — Not filled today. Earliest birth date allowed when age_restriction_type = date.
- `MAX_BIRTH_DATE` DATE — Not filled today. Latest birth date allowed when age_restriction_type = date.
- `GENDER` VARCHAR — Who may book: male, female or mixed (everyone).
- `CAPACITY` INT — Total places in the slot.
- `AVAILABLE_CAPACITY` INT — Places left right now. Goes down by one per booking (never below 0) and back up when a booking is cancelled. Current value only.
- `IS_ACTIVE` BOOLEAN — Whether the slot is open for booking in the app.
- `IS_CANCELLED` BOOLEAN — True when staff cancelled the slot; its bookings are cancelled with it.
- `CREATED_AT` TIMESTAMP_TZ — When the slot was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the slot was last changed in the app, including seat-count changes. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the slot was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_GROUPS — 233 rows

One row per group (class) members book into, for example the Sunday/Tuesday 5 pm group of a swimming season; a group belongs to one season and has a limited number of places. Built from the app's academies_programs_groups table, copied as-is: deleted groups stay with deleted_at set. Facts point here with group_sk; the season is season_id → dim_seasons.season_id (the natural id, not season_sk). capacity and available_capacity are the current state, not history, so they cannot give occupancy at a past date; capacity 0 or very large values are placeholders, and available_capacity goes below zero when staff overbook from the admin panel. Build: incremental merge on group_sk that picks up new and changed groups, including seat-count changes, each run.

- `GROUP_SK` VARCHAR — Row key of the group; hash of the app group id. Facts point here through their group_id column.
- `GROUP_ID` VARCHAR — Group id from the app (academies_programs_groups.id).
- `SEASON_ID` VARCHAR — Season the group belongs to, as the app's season id (dim_seasons.season_id, not season_sk). Season → program → academy gives the rest of the hierarchy.
- `NAME` VARCHAR — Group name shown to members and staff, often the days and time of its sessions.
- `CAPACITY` INT — Total places in the group, set by staff. 0 or very large values are placeholders. Current value only.
- `SCHEDULING_TYPE` VARCHAR — How sessions are booked: bundle (the member attends all of the group's weekly sessions). The only value in use.
- `MUST_CHOOSE_SESSIONS` INT — Not filled today. Number of sessions a member must pick in a group where members choose their sessions.
- `AVAILABLE_CAPACITY` INT — Places left right now. Goes down with each booking and back up on cancellation or when an unrenewed place is released after the cut-off date; below zero when staff overbook.
- `CREATED_AT` TIMESTAMP_TZ — When the group was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the group was last changed in the app, including seat-count changes. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the group was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_PROGRAMS — 78 rows

One row per program an academy offers, for example Beginners Swimming or Football Under-10; a program runs as seasons (dim_seasons) whose groups members book. Built from the app's academy programs (staging academies_programs), copied as-is: deleted programs stay with deleted_at set, and programs of test or deleted academies are kept although their academy is not in dim_academies. Facts point here with program_sk; the owning academy is academy_id → dim_academies.academy_id (the natural id, not academy_sk). Filter deleted_at is null only when the question is about what is offered today, since old bookings still point to deleted programs. Age limits use placeholders (0 = no minimum, 100 or 1000 = no maximum). Build: incremental merge on program_sk that picks up new and changed programs each run.

- `PROGRAM_SK` VARCHAR — Row key of the program; hash of the app program id. Facts point here through their program_id column.
- `PROGRAM_ID` VARCHAR — Program id from the app (academies_programs.id). dim_seasons.program_id points here.
- `ACADEMY_ID` VARCHAR — Academy that offers the program, as the app's academy id (dim_academies.academy_id, not academy_sk). Programs of test or deleted academies find no match.
- `TYPE_ID` VARCHAR — Program type or sport category, as the app's type id (dim_programs_types.program_type_id). Often empty: only some clubs use program types, and then not on every program.
- `LEVEL_ID` VARCHAR — Not filled today. Reserved for a program level; no level table exists in the app.
- `NAME` VARCHAR — Program name shown in the app. A rotation program names two sports (e.g. 'Basketball and Padel') and is split across both on the _sports facts.
- `DESCRIPTION` VARCHAR — Program description shown to members. Also matched by the academies_sport_weights seed to split a program unevenly across sports.
- `GENDER` VARCHAR — Who may join: male, female or mixed (everyone).
- `AGE_RESTRICTION_TYPE` VARCHAR — How age is checked: age (min_age / max_age in years) or date (min_birth_date / max_birth_date).
- `MIN_AGE` INT — Youngest age in years allowed, inclusive, when age_restriction_type = age. Empty or 0 = no minimum.
- `MAX_AGE` INT — Oldest age in years allowed, inclusive, when age_restriction_type = age. Empty or a placeholder such as 100 or 1000 = no maximum.
- `MIN_BIRTH_DATE` DATE — Earliest birth date allowed (oldest member) when age_restriction_type = date. Empty otherwise.
- `MAX_BIRTH_DATE` DATE — Latest birth date allowed (youngest member) when age_restriction_type = date. Empty otherwise.
- `IS_LOCKED` BOOLEAN — True when members must unlock the program before booking it, by passing an assessment or through an academy admin. New programs are locked by default.
- `SUBSCRIPTION_TYPE` VARCHAR — Billing model: pro_rata (joining mid-month pays less for sessions already passed), payment_day or upcoming_session (meaning of the last two not confirmed).
- `SETTINGS` VARIANT — JSON of program options, e.g. how many days before expiry members may ask to cancel or change group, min_age_to_book, and drop-in options.
- `CREATED_AT` TIMESTAMP_TZ — When the program was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the program was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the program was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_PROGRAMS_TYPES — 5 rows

One row per program type or sport category, for example Swimming or Football, for clubs that group their programs by type in the multi-sport booking flow. Built from the app's academies_programs_types table. Not every club uses types, so the table can be empty and most programs have no type; program_type_id on the facts is therefore often empty. When a program does have a type, its name decides the sport on the _sports facts before the academy name does. Join facts on program_type_sk (their program_type_id column) and dim_programs on program_type_id. Build: incremental merge on program_type_sk that picks up new types each run.

- `PROGRAM_TYPE_SK` VARCHAR — Row key of the program type; hash of the app type id. Facts point here through their program_type_id column.
- `PROGRAM_TYPE_ID` VARCHAR — Type id from the app (academies_programs_types.id). dim_programs.type_id points here.
- `NAME` VARCHAR — Type or sport name shown in the app. Mapped to a dim_sports name to resolve the sport of the type's programs.
- `IS_ACTIVE` BOOLEAN — Whether the type is in use in the app.
- `CREATED_AT` TIMESTAMP_TZ — When the type was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — Not filled today. When the type was last changed in the app.
- `DELETED_AT` TIMESTAMP_TZ — Not filled today. When the type was deleted in the app (soft delete).

### DIM_SEASONS — 77 rows

One row per season of a program: a time-boxed run such as the summer season of Beginners Swimming, with its dates and registration window; its groups (dim_groups) are the bookable classes. Built from the app's academies_programs_seasons table, copied as-is: old and deleted seasons stay with deleted_at set. Facts point here with season_sk; the season's program is program_id → dim_programs.program_id (the natural id, not program_sk). An empty end_date means an open-ended season, so bookings in it are not capped at a season end. is_visible only controls whether the dates are shown on the program page; do not use it as a hidden-season filter. Build: incremental merge on season_sk that picks up new and changed seasons each run.

- `SEASON_SK` VARCHAR — Row key of the season; hash of the app season id. Facts point here through their season_id column.
- `SEASON_ID` VARCHAR — Season id from the app (academies_programs_seasons.id). dim_groups.season_id points here.
- `PROGRAM_ID` VARCHAR — Program this season runs, as the app's program id (dim_programs.program_id, not program_sk).
- `NAME` VARCHAR — Season name shown in the app.
- `START_DATE` DATE — First day of the season.
- `END_DATE` DATE — Last day of the season; a booking's expiry_date is capped at it. Empty = open-ended season (no cap).
- `OPEN_REGISTRATION_DATE` TIMESTAMP — When members can start booking groups in this season. Booking before it is refused.
- `CLOSE_REGISTRATION_DATE` TIMESTAMP — Last moment for new bookings (end of the chosen day, 23:59:59). Renewals are still allowed after it. Empty = registration never closes.
- `IS_VISIBLE` BOOLEAN — Whether the app shows the season dates (start, end and registration window) on the program page. It does not hide the season itself.
- `CREATED_AT` TIMESTAMP_TZ — When the season was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the season was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the season was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_SPORTS — 9 rows

One row per academy sport or category, for example Football Academy, Swimming Academy or Unknown, used to group academy bookings and revenue by sport across academies. Built in dbt, not copied from the app: names are derived from program type names, academy names and the sports named in rotation program names (academies_sport_from_label macro), plus the sports in the academies_sport_weights seed and a fixed Unknown row for facts whose sport cannot be resolved. It exists because multi-sport academies sell several sports, so the academy name alone does not give the sport. Join fact_academies_bookings_sports and fact_academies_transactions_sports on sport_id = sport_sk; the parent facts carry no sport. Not the same as dim_performance_sports, the personal-training sports list. Build: incremental merge on sport_sk that re-derives the whole list each run, so a sport whose name disappears keeps its row; sport_sk is a hash of the name, so it stays stable while the name does.

- `SPORT_SK` VARCHAR — Row key of the sport; hash of sport_name, stable across rebuilds while the name stays the same. The _sports facts point here through sport_id.
- `SPORT_NAME` VARCHAR — Sport or category name, e.g. Football Academy, Swimming Academy, Fitness Academy, or Unknown (sport could not be resolved).
- `CREATED_AT` TIMESTAMP — Time of the last dbt run, which rewrites every row (Cairo time). Not an app date.
- `UPDATED_AT` TIMESTAMP — Time of the last dbt run (Cairo time). Same as created_at.

### DIM_SUBSCRIPTION_PLANS — 55 rows

Academy subscription plans, despite the generic name: gym plans are in dim_gym_subscription_plans. One row per priced plan a member can buy for an academy group, for example one month of Swimming for a set price. Built from the app's academy plans (staging academies_subscription_plans). The academy facts (fact_academies_bookings, fact_academies_transactions and their _sports copies) join on subscription_plan_id = plan_sk. Inactive and deleted plans stay and old bookings still point to them; there is no is_active column here, so use deleted_at IS NULL when listing plans on offer. Build: incremental merge on plan_sk; plans created or changed since the last run are re-read and nothing is deleted.

- `PLAN_SK` VARCHAR — Key of the academy plan in the warehouse (hash of the app plan id). The academy facts point here through subscription_plan_id.
- `PLAN_ID` VARCHAR — Plan id in the app (academies_subscription_plans.id).
- `ODOO_ID` VARCHAR — Odoo product id typed in by staff. Mostly empty or a placeholder such as 0 or 12345 (meaning not confirmed).
- `NAME` VARCHAR — Plan name shown to members.
- `DURATION_TYPE` VARCHAR — Unit of the plan length: months, days or weeks.
- `DURATION_AMOUNT` INT — Plan length in duration_type units. A booking covers its start date + this length - 1 day, capped at the season end.
- `PRICE` NUMBER — Full plan price, before pro-rata reductions and member discounts. 0 for free plans.
- `DISCOUNTED_PRICE` NUMBER — Optional sale price; when set it replaces price as the amount charged. Rarely used.
- `SAVE_PERCENTAGE` INT — Saving percentage label shown next to a sale price. Display only.
- `IS_FREEZING_ALLOWED` BOOLEAN — Whether a member may freeze (pause) a booking on this plan.
- `CREATED_AT` TIMESTAMP_TZ — When the plan was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the plan was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — When the plan was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_TRAINERS — 41 rows

One row per coach or instructor in the app, for example a swimming coach or a physio. Built from the app's trainers table, which academies and PerformancePlus share, so some trainers never coach an academy. Facts point here with trainer_sk: fact_academies_bookings.trainer_id and the personal-training facts. Trainers are switched off with is_active rather than deleted, so filter is_active for current staff. Names are personal data. Build: incremental merge on trainer_sk that picks up new and changed trainers each run.

- `TRAINER_SK` VARCHAR — Row key of the trainer; hash of the app trainer id. Facts point here through their trainer_id column.
- `TRAINER_ID` VARCHAR — Trainer id from the app (trainers.id).
- `ODOO_ID` VARCHAR — Id of the matching record in Odoo, typed in by staff. Mostly empty or a placeholder such as 0 (meaning not confirmed).
- `FIRST_NAME` VARCHAR — Trainer's first name. Personal data.
- `LAST_NAME` VARCHAR — Trainer's last name. Personal data.
- `FULL_NAME` VARCHAR — Trainer's full name as shown in the app. Personal data.
- `TITLE` VARCHAR — Job title shown in the app, e.g. Head Coach, Squash Coach or Physio.
- `IS_ACTIVE` BOOLEAN — Whether the trainer is active. Inactive trainers are hidden from members; use this rather than deleted_at.
- `CREATED_AT` TIMESTAMP_TZ — When the trainer profile was created in the app.
- `UPDATED_AT` TIMESTAMP_TZ — When the trainer profile was last changed in the app. Empty if never edited.
- `DELETED_AT` TIMESTAMP_TZ — Not filled today: trainers are switched off with is_active instead of being deleted.

### ACADEMIES_SPORT_WEIGHTS — 2 rows

One row per sport inside an explicit revenue-split rule for academy programs that do not share revenue evenly across the sports they name, for example a 'Skills and Swimming' program split 2 : 1 between TRAX Skills and Swimming Academy. Maintained by hand as a CSV in the dbt project. The academies models match each rule to a program by searching the lowercase match_pattern in the program's description or name (match_field), and use share / SUM(share) of the rule as the sport_weight in fact_academies_bookings_sports and fact_academies_transactions_sports; programs with no rule split evenly (1/n). Sports named only here are also added to dim_sports. Keep patterns specific: a program matched by two rules is duplicated in the _sports facts. Build: dbt seed; the whole file is loaded in every tenant and filtered by tenant when read, and a changed rule only reaches rows the incremental _sports facts rebuild, so run a full refresh of both after editing it.

- `TENANT` VARCHAR — Tenant code the rule applies to (matched to the TENANT setting of the dbt run, case-insensitive), or ALL for every tenant. Rows for other tenants are loaded but ignored.
- `RULE_ID` VARCHAR — Name of the split rule; the rows with the same rule_id together make up one split.
- `MATCH_FIELD` VARCHAR — Program field the pattern is searched in: description or name (dim_programs).
- `MATCH_PATTERN` VARCHAR — Lowercase regular expression searched (REGEXP_INSTR) in the lowercased program field; a program matches when it is found anywhere in the text.
- `SPORT_NAME` VARCHAR — Sport that receives part of the program's revenue, spelled exactly as the academies sport mapping produces it (e.g. TRAX Skills, Swimming Academy), so it lines up with dim_sports.
- `WEIGHT_SHARE` INT — Whole-number share of this sport within the rule, above 0; the sport's weight is weight_share / SUM(weight_share) over the rule (2 and 1 give 2/3 and 1/3).
<!-- CATALOG:END -->
