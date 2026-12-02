# Shared dimensions

The conformed dimensions every domain joins to: the calendar, people (members, partners, staff users), Odoo products, wallet merchants, the company, and the status / type lookups. Lookup values are listed in [`conventions.md`](conventions.md).

## People: members, partners, users

| Table | Who | Source | Facts point at it with |
|---|---|---|---|
| `DIM_MEMBERS` | Club members as the mobile app knows them, enriched from Odoo and the wallet | app | `MEMBER_ID`, `BOOKED_BY`, `BOOKED_FOR`, `JOINED_FOR` → `MEMBER_SK` |
| `DIM_PARTNERS` | Every Odoo contact: members, prospects, vendors, employees | Odoo | `PARTNER_ID`, `CENTRAL_PARTNER_ID` → `PARTNER_SK` |
| `DIM_USERS` | Internal staff accounts | Odoo | `USER_ID`, `CREATED_BY`, `UPDATED_BY` → `USER_SK` |

- **Member ↔ partner bridge:** `DIM_MEMBERS.ODOO_ID = DIM_PARTNERS.PARTNER_ID`.
- **Families:** a central member holds the membership; family members reference them. In `DIM_MEMBERS`, `MEMBERSHIP_TYPE` is `central` or `family`, and `CENTRAL_MEMBER_ID` holds the central member's app id (`= DIM_MEMBERS.MEMBER_ID` of the central row, the natural id). `RELATIONSHIP_TO_CENTRAL` names the relation.
- **Identify a member in output by `MEMBERSHIP_ID`** (the membership code). `MEMBER_SK` is an internal hash.
- **`DIM_PARTNERS.MEMBERSHIP_TYPE`** is broader: `central`, `member`, `other`, `vendor`, `employee`.

## Member segments used by the dashboards

Computed in Power BI from `DIM_MEMBERS.AGE`; rebuild with a `CASE`.

| Segmentation | Buckets |
|---|---|
| Age Bracket (Dining) | Child 0–12 · Teen 13–19 · Young Adult 20–35 · Adult 36–59 · Elderly 60+ · Unknown when `AGE` is NULL |
| Age Range (Sports) | TRAX Skills 3–5 · Rotation 6 · TRAX Athlete 7–9 · TRAX Pro 10–13 · TRAX Pro+ 14–16 · Youth 17–24 · Adults 25+ · Unknown otherwise |
| Kids | `AGE <= 14` |

## Metrics

Aliases: `m` = `DIM_MEMBERS`. Dated by `m.MEMBER_CREATED_AT` (INT key).

| Metric | Definition | SQL expression |
|---|---|---|
| Members Count | Members with a known age, by creation date | `COUNT(*)` where `m.AGE IS NOT NULL` |
| Kids Count | Members aged 14 or under | `COUNT(*)` where `m.AGE <= 14` |

## Reference queries

Members by age bracket and type:

```sql
SELECT m.MEMBERSHIP_TYPE,
       CASE WHEN m.AGE < 13 THEN 'Child 0-12'
            WHEN m.AGE < 20 THEN 'Teen 13-19'
            WHEN m.AGE < 36 THEN 'Young Adult 20-35'
            WHEN m.AGE < 60 THEN 'Adult 36-59'
            WHEN m.AGE >= 60 THEN 'Elderly 60+'
            ELSE 'Unknown' END AS age_bracket,
       COUNT(*) AS members
FROM DATA_WAREHOUSE.DIM_MEMBERS m
WHERE m.IS_TESTING = FALSE AND m.DELETED_AT IS NULL
GROUP BY 1, 2
ORDER BY 1, 2;
```

Whole-club net revenue by line of business and month. Not a dashboard metric: it stacks each domain's own net-revenue definition.

```sql
WITH lines AS (
    SELECT 'Dining' AS line, TRANSACTION_CREATED_AT AS date_key, TRANSACTION_TYPE_ID, AMOUNT
    FROM DATA_WAREHOUSE.FACT_DINING_TRANSACTIONS
    WHERE TRANSACTION_STATUS_ID = 1 AND MERCHANT IS NOT NULL
    UNION ALL
    SELECT 'Academies', TRANSACTION_CREATED_AT, TRANSACTION_TYPE_ID, AMOUNT
    FROM DATA_WAREHOUSE.FACT_ACADEMIES_TRANSACTIONS WHERE TRANSACTION_STATUS_ID = 1
    UNION ALL
    SELECT 'Courts', TRANSACTION_CREATED_AT, TRANSACTION_TYPE_ID, AMOUNT
    FROM DATA_WAREHOUSE.FACT_ASSETS_TRANSACTIONS WHERE TRANSACTION_STATUS_ID = 1
    UNION ALL
    SELECT 'Gym', TRANSACTION_CREATED_AT, TRANSACTION_TYPE_ID, AMOUNT
    FROM DATA_WAREHOUSE.FACT_GYM_TRANSACTIONS WHERE TRANSACTION_STATUS_ID = 1
    UNION ALL
    SELECT 'Personal training', TRANSACTION_CREATED_AT, TRANSACTION_TYPE_ID, AMOUNT
    FROM DATA_WAREHOUSE.FACT_PERFORMANCE_TRANSACTIONS WHERE TRANSACTION_STATUS_ID = 1
)
SELECT d.YEAR, d.MONTH, l.line,
       SUM(IFF(l.TRANSACTION_TYPE_ID = 1, l.AMOUNT, -l.AMOUNT)) AS net_revenue
FROM lines l
JOIN DATA_WAREHOUSE.DIM_DATE d ON d.DATE_KEY = l.date_key
WHERE l.TRANSACTION_TYPE_ID IN (1, 2)
GROUP BY d.YEAR, d.MONTH, l.line
ORDER BY d.YEAR, d.MONTH, l.line;
```

## Traps

- **Not every `DIM_MEMBERS` row is an active club member.** Many rows have no `MEMBERSHIP_ID` and `ALLOW_ACCESS_TO_APP = FALSE`. The dashboards count all rows with a known age; when the user asks for "members", ask whether they mean every profile or those holding a membership code.
- **`AGE` is one current value per member**, not the age at the time of a transaction.
- **`DIM_ODOO_PRODUCTS` is not `DIM_PRODUCTS`.** Odoo facts (sales, purchase, POS, journal items) use the Odoo product; dining order lines use the app menu product in `dining.md`.
- **`DIM_MERCHANTS` holds raw wallet merchant labels**, including test and deleted ones, with spellings that differ from restaurant and academy names. Use it to label a wallet transaction, not to group revenue by outlet.
- **`DIM_BRANCHES` has placeholder names** (`branch_a` …); branch is not yet a meaningful breakdown.
- **`DIM_USERS` are staff.** A member never appears there.

<!-- CATALOG:START (generated by scripts/build.py from the dbt yml; edit the yml, not this block) -->
## Table catalog

Schema `DATA_WAREHOUSE`. Row counts are a OWEST_PRODUCTION snapshot (2026-10-11): use them to spot empty tables, not as facts. `[PII]` marks personal data.

### DIM_ACCOUNTING_STATES — 18 rows

One row per Odoo document status shared by several finance and HR facts, for example 1 posted for a journal entry or 13 validate for an approved leave. Maintained by hand as a CSV in the dbt project; the models match the Odoo state text to name. The same code means the same word in every fact, but each fact uses its own subset: journal entries and items 1 posted, 2 draft, 3 cancel (use posted for the books); post-dated cheques 9 register, 7 deposit, 8 done (cleared), 6 bounce, 10 return, 3 cancel; leaves 2 draft, 11 confirm (waiting), 12 refuse, 13 validate (approved); job applications 15 progress, 14 closed. 4 sale, 5 sent, 16 approved, 17 rejected and 18 to_approve are not used by any current model. A state missing from the list (the leave second-approval validate1, the application status hired) leaves the fact's state_id empty. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=posted, 2=draft, 3=cancel, 4=sale, 5=sent, 6=bounce, 7=deposit, 8=done, 9=register, 10=return, 11=confirm, 12=refuse, 13=validate, 14=closed, 15=progress, 16=approved, 17=rejected, 18=to_approve.

- `STATE_SK` INT — Fixed code of the status; facts store it in state_id (fact_journal_entries, fact_journal_items, fact_pdc_payments, fact_leaves, fact_applications). Stable, so filtering on the code is safe.
- `NAME` VARCHAR — Status exactly as Odoo stores it (posted, draft, cancel, register, deposit, done, bounce, return, confirm, refuse, validate, progress, closed, ...); source rows are matched on this text.

### DIM_ASSESSMENTS_STATUS — 3 rows

One row per status of an academy assessment booking, for example 1 accepted for a child who passed the assessment. Maintained by hand as a CSV in the dbt project; fact_academies_assessments matches the app's status text to name and stores the code in status_id. Values: 3 pending (booked; also stays pending after the assessment when no result was set), 1 accepted (passed), 2 cancelled. The app also allows rejected and absent, which are not in the lookup and would leave status_id empty. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=accepted, 2=cancelled, 3=pending.

- `STATUS_SK` INT — Fixed code of the status, stored in fact_academies_assessments.status_id: 1 accepted, 2 cancelled, 3 pending.
- `NAME` VARCHAR — Status exactly as the club app stores it; source rows are matched on this text.

### DIM_BRANCHES — 5 rows

One row per club branch code used by the app's wallet transactions, for example 1 branch_a. Maintained by hand as a CSV in the dbt project with placeholder names (branch_a, branch_b, branch_c, branch_d, branch_f; there is no branch_e). The app, academies, courts, dining, gym and performance facts match transactions.branch_id to name and store the code in branch_id. In practice every club uses branch_a, so branch gives no split today; an empty branch_id means the row had no matching wallet transaction. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=branch_a, 2=branch_b, 3=branch_c, 4=branch_d, 5=branch_f.

- `BRANCH_SK` INT — Fixed code of the branch, stored in the facts' branch_id: 1 branch_a, 2 branch_b, 3 branch_c, 4 branch_d, 5 branch_f.
- `NAME` VARCHAR — Branch code exactly as the app stores it in transactions.branch_id (placeholder names); source rows are matched on this text.

### DIM_COMPANIES — 1 rows

One row per company (legal entity) set up in the club's Odoo ERP (res.company), for example the company that operates the club; one club's Odoo can hold more than one company. Built from the staging res_company table. Most Odoo facts (leads, sale orders, journal items, POS orders, customer-update forms) store company_sk in their company_id column: join there to split figures by legal entity. dim_crm_team, dim_sale_order_templates and dim_analytic_accounts hold the natural company_id instead, so join those on company_id. Build: incremental; each run merges companies changed in Odoo since the last run on company_id.

- `COMPANY_SK` VARCHAR — Key of the company: hash of the Odoo company id. Odoo facts store this value in company_id.
- `COMPANY_ID` INT — Odoo company id. The Odoo dimensions dim_crm_team, dim_sale_order_templates and dim_analytic_accounts hold this id in their company_id.
- `NAME` VARCHAR — Legal name of the company.
- `CREATED_BY` INT — Odoo user who created the company (dim_users.user_id, the Odoo id). Empty for the company created when Odoo was installed.
- `UPDATED_BY` INT — Odoo user who last changed the company (dim_users.user_id, the Odoo id).
- `CREATED_AT` TIMESTAMP_TZ — When the company was created in Odoo (Cairo time).
- `UPDATED_AT` TIMESTAMP_TZ — When the company was last changed in Odoo (Cairo time). Drives the incremental load.

### DIM_DATE — 7,670 rows

One row per calendar day, for example date_key 20260614 for 14 June 2026; the calendar covers the years 2019 to 2039. It is generated inside dbt, not loaded from any source. Every integer date column in the warehouse (YYYYMMDD, the club-local day) joins to date_key: join on the integer, not on a DATE. Group facts by year, quarter, month or day_of_week from here; the dashboards' week of month is LEAST(CEIL(day_of_month / 7.0), 5). Check the weekend flags before use: the model defines the club weekend as Thursday to Saturday, but the table was built by an older version that flags Saturday and Sunday (and still carries an extra full_date column), so filter day_of_week IN (4, 5, 6) for the club weekend until the table is rebuilt. Build: generated once on a full build; incremental runs add nothing, so changes to the model only appear after a full refresh.

- `DATE_KEY` INT — The day as an integer YYYYMMDD, e.g. 20260614. Primary key: every integer date column in the warehouse joins here.
- `FULL_DATE` TIMESTAMP — The same day as a timestamp at midnight. Left over from an earlier version of the model and no longer in its SQL, so it disappears on the next full rebuild: use date.
- `DATE` DATE — The day as a DATE.
- `YEAR` INT — Calendar year, e.g. 2026.
- `QUARTER` INT — Calendar quarter, 1 to 4.
- `MONTH` INT — Calendar month number, 1 (January) to 12 (December).
- `MONTH_NAME` VARCHAR — Three-letter English month name: Jan, Feb, ... Dec.
- `DAY_OF_MONTH` INT — Day of the month, 1 to 31. The dashboards' week of month is LEAST(CEIL(day_of_month / 7.0), 5): days 1-7 = week 1 ... days 29-31 = week 5.
- `DAY_OF_WEEK` INT — Day of the week: 0 = Sunday, 1 = Monday ... 6 = Saturday.
- `DAY_OF_YEAR` INT — Day number within the year, 1 to 366.
- `DAY_NAME` VARCHAR — Three-letter English day name: Sun, Mon, Tue, Wed, Thu, Fri, Sat.
- `IS_WEEKEND` BOOLEAN — Weekend flag. Check before use: the table as built flags Saturday and Sunday, while the model SQL defines the club weekend as Thursday to Saturday (day_of_week 4-6) and only a full rebuild applies it. Until then use day_of_week IN (4, 5, 6) for the club weekend.
- `IS_WEEKDAY` BOOLEAN — Opposite of is_weekend: true on the days is_weekend does not flag. Same caveat: the table as built flags Monday to Friday, the model SQL Sunday to Wednesday.

### DIM_DELIVERY_METHOD — 2 rows

One row per way a dining order reaches the member, for example 2 delivery for an order a waiter brings to a zone in the club. Maintained by hand as a CSV in the dbt project; fact_dining_orders, fact_dining_orders_products and fact_dining_variants_options match the order's delivery_method to name and store the code in delivery_method_id. Values: 1 pickup (member collects at the restaurant), 2 delivery (a waiter brings it to a zone in the club). Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=pickup, 2=delivery.

- `DELIVERY_METHOD_SK` INT — Fixed code, stored in the dining facts' delivery_method_id: 1 pickup, 2 delivery.
- `NAME` VARCHAR — Delivery method exactly as the club app stores it on the order; source rows are matched on this text.

### DIM_DINING_STAGES — 6 rows

One row per progress stage of a dining order, for example 5 delivered. Maintained by hand as a CSV in the dbt project; fact_dining_orders, fact_dining_orders_products and fact_dining_variants_options match the order's current stage to name and store the code in dining_stage_id. Values: 1 in_preparation, 2 ready_for_pickup, 3 delivery_accepted (a waiter took the delivery), 4 delivery_picked_up (waiter on the way), 5 delivered (handed over; also closes pickup orders), 6 cancelled. The app's first stage, pending (placed, waiting for the restaurant), is missing: fact_dining_orders leaves such orders out until they move on, and the other dining facts show an empty dining_stage_id. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=in_preparation, 2=ready_for_pickup, 3=delivery_accepted, 4=delivery_picked_up, 5=delivered, 6=cancelled.

- `DINING_STAGE_SK` INT — Fixed code of the stage, stored in the dining facts' dining_stage_id: 1 in_preparation, 2 ready_for_pickup, 3 delivery_accepted, 4 delivery_picked_up, 5 delivered, 6 cancelled.
- `NAME` VARCHAR — Stage exactly as the club app stores it on the order; source rows are matched on this text.

### DIM_DRAFT_RFQ_STATES — 3 rows

One row per status of a supplier offer (draft RFQ) collected for a purchase request, for example 1 approved for the offer purchasing chose. Maintained by hand as a CSV in the dbt project; fact_purchase_order_request_lifecycle matches the offer's state to name and stores the code in rfq_state_id. Values: 2 draft (collected, not decided), 1 approved (chosen; normally turned into a purchase order), 3 rejected. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=approved, 2=draft, 3=rejected.

- `DRAFT_RFQ_STATE_SK` INT — Fixed code, stored in fact_purchase_order_request_lifecycle.rfq_state_id: 1 approved, 2 draft, 3 rejected.
- `NAME` VARCHAR — Offer status exactly as Odoo stores it (draft_rfq.state); source rows are matched on this text.

### DIM_HOUR — 0 rows

One row per hour of the day, 0 to 23, for example hour 18 = 6 PM in the Evening bucket. Generated by dbt (no source table) for facts that carry an hour column, such as fact_access_events.hour_id and fact_acrux_chat_messages.message_hour_id / read_hour_id. Join on hour_key; the facts' hour columns already hold the hour, so the join only adds labels (12-hour form, time-of-day bucket, business-hours flag). Can be empty in a club where the table existed before dbt first built it; use the fact's hour column directly then. Build: the 24 rows are generated only on the first build or a full refresh; normal incremental runs add nothing.

- `HOUR_KEY` INT — Hour of day, 0-23. Join key for the facts' hour columns (hour_id, message_hour_id, read_hour_id).
- `HOUR_24` INT — Same hour in 24-hour form, 0-23.
- `HOUR_12` INT — Hour in 12-hour form, 1-12 (hour 0 shows as 12).
- `AM_PM` VARCHAR — AM for hours 0-11, PM for 12-23.
- `HOUR_START_TIME` VARCHAR — Start of the hour as text HH:00:00.
- `HOUR_END_TIME` VARCHAR — End of the hour as text HH:59:59.
- `TIME_OF_DAY` VARCHAR — Bucket: Night (0-5 and 21-23), Morning (6-11), Afternoon (12-17) or Evening (18-20).
- `IS_BUSINESS_HOURS` BOOLEAN — True for hours 9 to 17 inclusive (09:00 to 17:59).

### DIM_INVOICE_STATES — 3 rows

One row per billing status of a purchase order, for example 3 invoiced once the vendor bill covers the whole order. Maintained by hand as a CSV in the dbt project; fact_purchase_orders and fact_purchase_order_lines match the PO's invoice_status to name and store the code in invoice_state_id. Values: 2 no (nothing to bill yet), 1 to invoice (vendor bill expected), 3 invoiced (fully billed). Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=to invoice, 2=no, 3=invoiced.

- `INVOICE_STATE_SK` INT — Fixed code, stored in the purchase facts' invoice_state_id: 1 to invoice, 2 no, 3 invoiced.
- `NAME` VARCHAR — Billing status exactly as Odoo stores it (purchase_order.invoice_status, with a space in 'to invoice'); source rows are matched on this text.

### DIM_LINE_STATES — 4 rows

One row per status of an Odoo sale order, for example 1 sale for a confirmed order. Maintained by hand as a CSV in the dbt project; fact_sale_orders and fact_sale_order_line match the order state to name and store the code in state_id. Values: 2 draft (quotation), 4 sent (quotation sent to the customer), 1 sale (confirmed order), 3 cancel. Use 1 sale for confirmed sales. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=sale, 2=draft, 3=cancel, 4=sent.

- `STATE_SK` INT — Fixed code, stored in fact_sale_orders.state_id and fact_sale_order_line.state_id: 1 sale, 2 draft, 3 cancel, 4 sent.
- `NAME` VARCHAR — Sale order status exactly as Odoo stores it; source rows are matched on this text.

### DIM_MEMBERS — 18,731 rows

One row per person in the club app, for example a central member, their spouse or child, household help, club staff or a guest. Built from the app's member registry (staging members), enriched from the member's Odoo contact (staging contacts, via odoo_id: referral and family counts, plus fallbacks for membership code, name, gender and age) and with the wallet badge from staging sync_members. App facts point here with member_id, booked_by and booked_for (member_sk); the bridge to Odoo is odoo_id = dim_partners.partner_id. For reporting filter is_testing = false and deleted_at is null, and use persona to separate members from staff and guests; membership_id can be empty and is not unique, so use it to identify people in output but not as a join key without care. age is one current value per member, not the age at the time of a transaction; the dashboard Members Count is the number of rows with a known age, dated by member_created_at. Build: incremental merge on member_sk; only members created or changed in the app since the last run are reloaded, so the Odoo-side values (referral and family counts) and age refresh only when the app member changes.

- `MEMBER_SK` VARCHAR — Member key: hash of the app member id. The value facts store in member_id, booked_by and booked_for.
- `MEMBER_ID` VARCHAR — Member id in the club app. central_member_id and second_parent_id hold this id, not member_sk.
- `BRANCH_ID` VARCHAR — App database schema the member came from. Always master, because members are shared across branches; not a branch breakdown.
- `ODOO_ID` VARCHAR — Odoo contact this member comes from (dim_partners.partner_id, natural id). Also the member's wallet consumer id in Paymob Sync. Some members have no matching Odoo contact.
- `MEMBERSHIP_ID` VARCHAR [PII] — Membership code printed on the member card: a family code plus a member suffix (app value, else the Odoo contact's code). Empty on some rows and not unique: several rows can share a code. Personal data.
- `FULL_NAME` VARCHAR [PII] — Member's full name (app value, else the Odoo contact name). Personal data.
- `GENDER` VARCHAR [PII] — male or female (app value, else the Odoo contact's). Empty when not given.
- `DATE_OF_BIRTH` DATE [PII] — Member's date of birth, copied by the app from the Odoo contact's birthday. Personal data; contains some impossible dates.
- `AGE` INT [PII] — Age in whole years: calendar-year difference between date_of_birth and the day the row was loaded (so up to one year high before the birthday), else the Odoo contact's age in years. Computed at load and not refreshed until the member changes. Has impossible values (negative or far above 100). Rows with an age feed the dashboard Members Count.
- `HEIGHT` NUMBER [PII] — Height from the member's health profile in the app, presumably in cm (unit not confirmed). Rarely filled; includes 0 and impossible values.
- `WEIGHT` NUMBER [PII] — Weight from the member's health profile, presumably in kg (unit not confirmed). Rarely filled; includes 0 and impossible values.
- `PERSONA` VARCHAR — Kind of app user: member, employee (club staff) or guest.
- `MEMBERSHIP_FINALIZED_DATE` TIMESTAMP — Almost never filled. Intended: date the membership was finalised.
- `MEMBERSHIP_RENEWED_DATE` TIMESTAMP — Not filled today. Intended: date the membership was last renewed.
- `MEMBERSHIP_TYPE` VARCHAR — central (the main member holding the family membership) or family (a dependant linked to a central member).
- `CENTRAL_MEMBER_ID` VARCHAR — Central member of this member's family, as the app member id (dim_members.member_id, not member_sk). Empty for central members.
- `RELATIONSHIP_TO_CENTRAL` VARCHAR — Relationship to the central member: spouse, child, parent, sibling, step_child, x_spouse (ex-spouse), support (household help; meaning not confirmed) or nany. Empty for central members.
- `SECOND_PARENT_ID` VARCHAR — Second parent of a child, who also receives booking notifications, as the app member id (dim_members.member_id). Almost never filled.
- `ACCESS_CLIENT_ID` VARCHAR — Member's carrier id in the NEDAP gate system (dim_carriers.carrier_id, natural id). Empty if gate access was never set up; many filled ids are not found in dim_carriers.
- `ACCESS_PASS_REFERENCE` VARCHAR — Badge number of the member's gate pass in NEDAP. Rarely matches what the gate readers log, so not a reliable link to access events.
- `ARCHIVED` BOOLEAN — True when the member is archived, which blocks app and gate access. Empty on older rows; treat empty as false.
- `ALLOW_ACCESS_TO_APP` BOOLEAN — Whether the member may log in to the club app (from the Odoo contact's allow-app flag).
- `ALLOW_ACCESS_TO_GATE` BOOLEAN — Whether the member may pass the club gates. Turning it off blocks the member's NEDAP carrier.
- `REFERRER_COUNT` INT — Number of people the member's Odoo contact referred for membership. Empty when the member has no Odoo contact.
- `REFERRER_COUNT_FAMILY` INT — Number of families the member's Odoo contact referred (meaning not confirmed). Has a few negative values; empty without an Odoo contact.
- `FAMILY_MEMBERS_COUNT` INT — Number of family members linked to the member's Odoo contact. A per-person figure: do not sum it across members. Empty without an Odoo contact.
- `WALLET_BADGE` VARCHAR — Member's wallet badge number in Paymob Sync, the join key to the wallet ledger's from_badge / to_badge. Empty when the member has no wallet.
- `IS_TESTING` BOOLEAN — True for QA test accounts. Exclude from reporting; facts keep these members' rows.
- `MEMBER_CREATED_AT` INT — Day the member was created in the app (YYYYMMDD; dim_date.date_key). The date the dashboard Members Count uses.
- `CREATED_AT` TIMESTAMP_TZ — When the member was created in the app (else the Odoo contact's creation time).
- `UPDATED_AT` TIMESTAMP_TZ — When the member was last changed in the app (else the Odoo contact's last change). Drives the incremental reload.
- `DELETED_AT` TIMESTAMP_TZ — When the member was deleted in the app (soft delete); the row stays here. Empty = not deleted.

### DIM_MEMBER_BRIDGE_TYPES — 3 rows

One row per kind of customer-update form in Odoo, the form that adds or links a person to a central (primary) member's membership, for example 1 new_member when a central member adds a new child. Maintained by hand as a CSV in the dbt project; fact_customer_update_bridge matches the form's member_bridge_type to name and stores the code in bridge_id. Values: 1 new_member (a new person added under a central member), 2 central (the central member's own form), 3 family_member (an existing contact linked to a central member). Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=new_member, 2=central, 3=family_member.

- `BRIDGE_SK` INT — Fixed code, stored in fact_customer_update_bridge.bridge_id: 1 new_member, 2 central, 3 family_member.
- `NAME` VARCHAR — Form type exactly as Odoo stores it (customer_update_bridge.member_bridge_type); source rows are matched on this text.

### DIM_MERCHANTS — 33 rows

Wallet merchant lookup, loaded by the wallet pipeline (not a dbt model). One row per wallet merchant name. Wallet transaction facts carry MERCHANT_ID -> MERCHANT_SK. Names are raw wallet labels and include test and deleted merchants.

- `MERCHANT_SK` INT
- `NAME` VARCHAR
- `CREATED_AT` TIMESTAMP_TZ
- `UPDATED_AT` TIMESTAMP_TZ

### DIM_MODULES — 10 rows

One row per club service a wallet transaction pays for, for example 1 dining. Maintained by hand as a CSV in the dbt project; the academies, courts, dining, gym and performance facts match transactions.module to name and store the code in module_id. Values: 1 dining, 2 academies, 3 assets_rental (courts and other bookable assets), 4 trainings, 5 gym, 6 wallet (top-ups and transfers), 7 guest_invitation, 8 events, 9 bills, 10 pos (purchases at a POS terminal). The app's performance module is missing, so personal-training payments made under it have an empty module_id; events and bills do not occur in the app data. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=dining, 2=academies, 3=assets_rental, 4=trainings, 5=gym, 6=wallet, 7=guest_invitation, 8=events, 9=bills, 10=pos.

- `MODULE_SK` INT — Fixed code of the service, stored in the facts' module_id: 1 dining, 2 academies, 3 assets_rental, 4 trainings, 5 gym, 6 wallet, 7 guest_invitation, 8 events, 9 bills, 10 pos.
- `NAME` VARCHAR — Service exactly as the app stores it in transactions.module; source rows are matched on this text.

### DIM_ODOO_CATEGORIES — 124 rows

One row per product category in Odoo ERP (`product.category`), for example "Sports / Trax" or "Clinic". Built from staging product_category; only the full path is loaded, and the parent is the part before the last ' / '. Purchase facts join on category_sk. dim_odoo_products holds the category's natural id, so join it to category_id here, or use the path columns already on dim_odoo_products. Archived categories are not loaded. Build: incremental merge on category_sk that picks up categories changed in Odoo since the last run.

- `CATEGORY_SK` VARCHAR — Category key: hash of the Odoo category id. Purchase facts' category_id points here.
- `CATEGORY_ID` INT — Odoo id of the category (product.category). dim_odoo_products.category_id holds this id.
- `NAME` VARCHAR — Full category path, parent names first, separated by ' / ', e.g. 'Sports / Trax'.
- `IS_ASSETS` BOOLEAN — Not filled today. Custom flag, likely marking categories of fixed-asset items (meaning not confirmed).
- `CREATED_BY` INT — Odoo user who created the category, as the natural Odoo user id (dim_users.user_id).
- `UPDATED_BY` INT — Odoo user who last changed the category, as the natural Odoo user id (dim_users.user_id).
- `CREATED_AT` TIMESTAMP_TZ — When the category was created in Odoo (Cairo time).
- `UPDATED_AT` TIMESTAMP_TZ — When the category was last changed in Odoo (Cairo time).

### DIM_ODOO_PRODUCTS — 1,706 rows

One row per product (variant) in Odoo ERP (`product.product`): everything the club sells, buys or stocks, for example shop snacks, academy kits, guest tickets or maintenance supplies. Built from staging product_product, with the Odoo category path split into its first three levels. Odoo facts (POS lines, sale order lines, journal items, purchase lines) join on product_sk; app dining facts use dim_products instead. Archived products are not loaded, so some Odoo lines have no product here. qty_available and purchased_product_qty are snapshots from the product's last change in Odoo, not current or daily figures. Build: incremental merge on product_sk that picks up products changed in Odoo since the last run.

- `PRODUCT_SK` VARCHAR — Product key: hash of the Odoo product id. Odoo facts (POS, sales, journal and purchase lines) point here.
- `PRODUCT_ID` INT — Odoo id of the product variant (product.product).
- `NAME` VARCHAR — Product name.
- `PURCHASED_PRODUCT_QTY` FLOAT — Quantity bought from vendors on confirmed purchase orders in the year before the product was last loaded. Snapshot refreshed only when the product changes in Odoo.
- `QTY_AVAILABLE` FLOAT — Quantity on hand when the product was last loaded; negative when more was sold or used than received. Snapshot refreshed only when the product changes in Odoo.
- `CATEGORY_ID` INT — Odoo product category, as the natural Odoo id (dim_odoo_categories.category_id, not category_sk).
- `CATEGORY_NAME` VARCHAR — Full category path, parent first, separated by ' / ', e.g. 'Sports / Trax'.
- `CATEGORY_LEVEL_1` VARCHAR — First part of the category path, e.g. All or Clinic.
- `CATEGORY_LEVEL_2` VARCHAR — Second part of the category path. Empty text (not NULL) when the path has one level.
- `CATEGORY_LEVEL_3` VARCHAR — Third part of the category path. Empty text (not NULL) when the path is shorter; deeper levels are not split out.
- `CREATED_BY` INT — Odoo user who created the product, as the natural Odoo user id (dim_users.user_id).
- `UPDATED_BY` INT — Odoo user who last changed the product, as the natural Odoo user id (dim_users.user_id).
- `CREATED_AT` TIMESTAMP_TZ — When the product was created in Odoo (Cairo time).
- `UPDATED_AT` TIMESTAMP_TZ — When the product was last changed in Odoo (Cairo time); the stock figures date from this change.

### DIM_ORDER_STATES — 7 rows

One row per status of an Odoo purchase order, for example 6 purchase for a confirmed order. Maintained by hand as a CSV in the dbt project; fact_purchase_orders, fact_purchase_order_lines and fact_purchase_order_request_lifecycle match the PO state to name and store the code in order_state_id. Values: 2 draft (request for quotation), 7 sent (quotation e-mailed to the vendor; rarely used), 1 accounting_approve and 5 final_approve (club approval steps), 6 purchase (confirmed order), 4 done (locked), 3 cancel. Committed spend = 6 or 4. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=accounting_approve, 2=draft, 3=cancel, 4=done, 5=final_approve, 6=purchase, 7=sent.

- `ORDER_STATE_SK` INT — Fixed code, stored in the purchase facts' order_state_id: 1 accounting_approve, 2 draft, 3 cancel, 4 done, 5 final_approve, 6 purchase, 7 sent.
- `NAME` VARCHAR — PO status exactly as Odoo stores it (purchase_order.state); source rows are matched on this text.

### DIM_PARTNERS — 9,860 rows

One row per contact in the club's Odoo ERP (res.partner): mostly club members, for example a central (main) member and, as separate rows, each family member on the membership, but also vendors, employees, coaches and other partners. Built from the staging contacts table, with tag names looked up in res_partner_category. Odoo facts (leads, sale orders, journal entries and items, POS orders, helpdesk tickets, purchases, customer-update forms) store partner_sk in their partner_id column; partners are not app members, and dim_members.odoo_id = partner_id links the two. Filter membership_type ILIKE 'central' for central members (values are lower case); the MX metrics also read membership_date, the card stage, the referral counts and the tags from here. Odoo false arrives as empty, so the access flags are true or empty, and contacts archived in Odoo keep their last loaded values. Contains personal data (name, phone, email, birth date). Build: incremental; each run merges contacts changed in Odoo since the last run on partner_sk, and rows are never deleted.

- `PARTNER_SK` VARCHAR — Key of the contact: hash of the Odoo contact id. Odoo facts store this value in partner_id (and central_partner_id).
- `PARTNER_ID` VARCHAR — Odoo contact id (res.partner id, stored as text). dim_members.odoo_id holds the same id and links an app member to the contact.
- `MEMBERSHIP_CODE` VARCHAR [PII] — Membership code: family code plus member suffix, the same code as dim_members.membership_id. Empty for non-members.
- `MEMBERSHIP_TYPE` VARCHAR — Kind of contact, lower case: central (main member), member (family member; the app calls it family), vendor, employee, coach, waiter or other. Empty for some contacts. Filter with ILIKE 'central' for central members.
- `MEMBERSHIP_DATE` DATE — Date the membership started (contract signed). The Signed Contracts metric counts it, but it is rarely filled in Odoo: check its fill before using that metric.
- `NAME` VARCHAR [PII] — Contact name. Personal data.
- `PHONE` VARCHAR [PII] — Phone number. Personal data.
- `EMAIL` VARCHAR [PII] — Email address. Personal data.
- `GENDER` VARCHAR [PII] — male or female. Empty when not recorded.
- `DATE_OF_BIRTH` DATE [PII] — Date of birth (Odoo birthday field, the one the app uses). Personal data.
- `CITY_ID` INT — City of residence: id of an Odoo city record, parsed from the Odoo reference. The city table is not loaded (meaning not confirmed).
- `DEVELOPER_ID` VARCHAR — Not filled today. Intended for the property developer linked to the contact, as an Odoo id (meaning not confirmed).
- `DEVELOPER_NAME` VARCHAR [PII] — Not filled today. Intended for the name of the property developer linked to the contact.
- `OCCUPATION_COMPANY_NAME` VARCHAR [PII] — Company the contact works for, from the membership application. Personal data.
- `REFERRER_COUNT_FAMILY` INT — Number of families this contact referred (custom Odoo field; meaning not confirmed). A few rows hold -1. Summed over central partners with a value above 0 for Number of referrals per referring member.
- `REFERRER_COUNT` INT — Number of people this contact referred for membership (custom Odoo field). No of referrers counts contacts with a value above 0.
- `RELATIONSHIP_TO_CENTRAL_MEMBER` VARCHAR — Relationship to the central member: Child, Spouse, Parent, Nany (nanny), Step-child, Ex-spouse or Sibling. Empty for central members and non-members.
- `HIGHEST_LEVEL_OF_EDUCATION_RECEIVED` VARCHAR [PII] — Highest education level from the membership application: University Degree, Student, Masters Degree, PHD or High School Diploma. Personal data.
- `ALREADY_MEMBER` VARCHAR — Not filled today. Intended as a flag that the contact was already a member (Odoo Studio field).
- `CONTACT_STAGE_NAME` VARCHAR — Member card production stage: Created, New, To be Printed, Ready To Pickup, Delivered, Redesign, Print Again and similar (meaning inferred from the names). Cards delivered counts central partners at Delivered.
- `CATEGORY_ID` VARCHAR — Odoo tag ids on the contact, as list text like '[1, 2]' (res_partner_category ids). Empty when untagged.
- `CATEGORY_NAME` VARCHAR — Names of the contact's tags, comma-separated, each as its full tag path. '=' finds contacts carrying only that tag (what the dashboard does for Yearly Membership Free Access); ILIKE '%tag%' finds every contact carrying it. Tags archived in Odoo are left out.
- `ALLOW_ACCESS_TO_GATE` BOOLEAN — True when the contact may pass the club gates. Empty means false (Odoo false arrives as empty).
- `ALLOW_ACCESS_TO_APP` BOOLEAN — True when the contact may use the club app. Empty means false (Odoo false arrives as empty).
- `CRM_STAGE` VARCHAR — Membership sales stage set on the contact (Odoo Studio field): New, Referral To be Interviewed, Referral Accepted, Downpayment Done, Bank Transfers, Membership Finalized, HAP Verification Pending, Refund or Cancelled. Not the stage of a CRM lead (that is fact_leads.stage_id).
- `CARD_STAGE_LAST_UPDATE` INT — Day the card production stage (contact_stage_name) last changed (YYYYMMDD; dim_date.date_key). Dates the Cards delivered metric.
- `CREATED_BY` INT — Odoo user who created the contact (dim_users.user_id, the Odoo id, not user_sk).
- `UPDATED_BY` INT — Odoo user who last changed the contact (dim_users.user_id, the Odoo id, not user_sk).
- `PARTNER_CREATED_AT` INT — Day the contact was created in Odoo (YYYYMMDD; dim_date.date_key). Dates the Central Members and No of referrers metrics.
- `CREATED_AT` TIMESTAMP_TZ — When the contact was created in Odoo (Cairo time).
- `UPDATED_AT` TIMESTAMP_TZ — When the contact was last changed in Odoo (Cairo time). Drives the incremental load.

### DIM_PAYMENTS_MEDIUM — 4 rows

One row per channel a wallet transaction was made through, for example 3 nfc for a card or wristband tap at a POS terminal. Maintained by hand as a CSV in the dbt project; the academies, courts, dining, gym and performance facts match transactions.payment_medium to name and store the code in payment_medium_id. Values: 1 app (member app), 2 qr (QR-code payment; does not occur in the app data, meaning not confirmed), 3 nfc (card or wristband tap at a POS terminal), 4 admin_panel (entered by staff). Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=app, 2=qr, 3=nfc, 4=admin_panel.

- `PAYMENT_MEDIUM_SK` INT — Fixed code of the channel, stored in the facts' payment_medium_id: 1 app, 2 qr, 3 nfc, 4 admin_panel.
- `NAME` VARCHAR — Channel exactly as the app stores it in transactions.payment_medium; source rows are matched on this text.

### DIM_PAYMENTS_METHOD — 4 rows

One row per way a payment was funded, for example 1 wallet for a booking paid from the member's app balance. Maintained by hand as a CSV in the dbt project; most app facts match transactions.payment_method to name, while fact_dining_transactions and fact_amenities_transactions set the code by rule. Values: 1 wallet (member's app balance), 2 visa (bank card: card top-ups, and card payments at Paymob Accept terminals in dining and amenities), 3 app and 4 counter (Paymob Sync dining payments with or without a matching app transaction; fact_dining_transactions only). Apple Pay is not in the lookup, so those rare payments have an empty payment_method_id. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=wallet, 2=visa, 3=app, 4=counter.

- `PAYMENT_METHOD_SK` INT — Fixed code, stored in the facts' payment_method_id: 1 wallet, 2 visa, 3 app, 4 counter.
- `NAME` VARCHAR — Payment method as the app stores it in transactions.payment_method (wallet, visa), or the label a model assigns (app, counter); source rows are matched on this text.

### DIM_PURCHASE_STATES — 4 rows

One row per status of the purchase order line that fulfils a purchase request line, for example 1 purchase for a confirmed order line. Maintained by hand as a CSV in the dbt project; fact_purchase_request_allocations matches the allocation's purchase_state to name and stores the code in purchase_state_id. Values: 2 draft, 1 purchase (confirmed), 4 done, 3 cancel. The PO approval steps accounting_approve and final_approve are missing, so allocations on POs in those steps have an empty purchase_state_id. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=purchase, 2=draft, 3=cancel, 4=done.

- `PURCHASE_STATE_SK` INT — Fixed code, stored in fact_purchase_request_allocations.purchase_state_id: 1 purchase, 2 draft, 3 cancel, 4 done.
- `NAME` VARCHAR — PO line status exactly as Odoo stores it (purchase_request_allocation.purchase_state); source rows are matched on this text.

### DIM_REQUEST_STATES — 6 rows

One row per status of an Odoo purchase request, for example 5 to_approve for a submitted request. Maintained by hand as a CSV in the dbt project; fact_purchase_requests and fact_purchase_order_request_lifecycle match the request state to name and store the code in request_state_id. Values: 2 draft (being prepared), 5 to_approve (submitted), 6 accounting_approve (waiting for accounting; meaning not confirmed), 1 approved, 4 done (handled by purchasing; not necessarily bought), 3 rejected. inventory_approved, a stock-check step some clubs use, is missing, so a request in that step has an empty request_state_id. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=approved, 2=draft, 3=rejected, 4=done, 5=to_approve, 6=accounting_approve.

- `REQUEST_STATE_SK` INT — Fixed code, stored in request_state_id: 1 approved, 2 draft, 3 rejected, 4 done, 5 to_approve, 6 accounting_approve.
- `NAME` VARCHAR — Request status exactly as Odoo stores it (purchase_request.state); source rows are matched on this text.

### DIM_TRANSACTIONS_STATUS — 3 rows

One row per outcome of a payment, for example 1 success. Maintained by hand as a CSV in the dbt project; the app payment and booking facts match the wallet or Paymob status to name and store the code in transaction_status_id (fact_dining_transactions also maps Paymob Accept statuses to the same codes). Values: 1 success (money moved; the filter for revenue), 2 failed, 3 pending (Paymob rows are not updated after the first load, so a pending one may have completed later). Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=success, 2=failed, 3=pending.

- `STATUS_SK` INT — Fixed code, stored in the facts' transaction_status_id: 1 success, 2 failed, 3 pending. Filter 1 for revenue.
- `NAME` VARCHAR — Status exactly as the source stores it (wallet transactions, Paymob Sync); source rows are matched on this text.

### DIM_TRANSACTIONS_TYPES — 6 rows

One row per kind of wallet or payment movement, for example 5 recharge for a wallet top-up. Maintained by hand as a CSV in the dbt project; the app payment and booking facts match the wallet or Paymob type to name and store the code in transaction_type_id. Values: 1 purchase, 2 refund (a separate positive row dated when the refund happened), 3 cash_in and 4 cash_out (cash at a POS counter), 5 recharge (wallet top-up), 6 transfer (member to member). Only 1 and 2 are revenue; 3 to 6 are wallet movements. Build: dbt seed from a CSV; identical in every tenant and changed only by editing the file. Values: 1=purchase, 2=refund, 3=cash_in, 4=cash_out, 5=recharge, 6=transfer.

- `TYPE_SK` INT — Fixed code, stored in the facts' transaction_type_id: 1 purchase, 2 refund, 3 cash_in, 4 cash_out, 5 recharge, 6 transfer.
- `NAME` VARCHAR — Type exactly as the source stores it (wallet transactions, Paymob Sync lower-cased); source rows are matched on this text.

### DIM_USERS — 192 rows

One row per user account of the Odoo ERP (res.users), for example a customer-service agent or an HR officer. Built from staging res_users; gender, age, job title, department and coach come from the linked employee record and are empty for the many users without one, which are probably portal or integration logins (not confirmed). Odoo facts point here with user_id, created_by and updated_by (user_sk), e.g. the agent on a chat message; app members are not in this table. Archived Odoo users are not loaded, so some fact user keys stay empty. company_id, coach_id, department_id, created_by and updated_by in this table are natural Odoo ids, not _sk keys. Personal data: names and ages. Build: incremental merge on user_sk; users changed in Odoo since the last run are reloaded, and age is computed at that moment.

- `USER_SK` VARCHAR — User key: hash of the Odoo user id. Facts store it in user_id, created_by and updated_by.
- `USER_ID` INT — Odoo user id (res.users). Other dimensions' created_by / updated_by hold this natural id.
- `NAME` VARCHAR — User's name. Personal data.
- `GENDER` VARCHAR — Gender from the linked employee record. Empty for users without one.
- `AGE` INT — Age in years from the linked employee's birthday: calendar-year difference, computed when the user was last loaded. Empty for users without an employee record.
- `JOB_TITLE` VARCHAR — Job title from the linked employee record. Empty for users without one.
- `COMPANY_ID` INT — User's default Odoo company, as the natural id (dim_companies.company_id, not company_sk).
- `COACH_ID` INT — Coach of the linked employee, as the Odoo employee id (dim_employees.employee_id), not a user id. Empty for users without an employee record.
- `DEPARTMENT_ID` INT — Department of the linked employee, as the Odoo department id (dim_departments.department_id). Empty for users without an employee record.
- `CREATED_BY` INT — Odoo user who created this user, as the natural user id (dim_users.user_id).
- `UPDATED_BY` INT — Odoo user who last changed this user, as the natural user id (dim_users.user_id).
- `CREATED_AT` TIMESTAMP_TZ — When the user was created in Odoo.
- `UPDATED_AT` TIMESTAMP_TZ — When the user was last changed in Odoo. Drives the incremental reload.
<!-- CATALOG:END -->
