# Membership sales and member experience (MX)

The Odoo side of acquiring and servicing members: CRM leads and the referral funnel, signed memberships, sale orders (bracelets, yearly fees, parent additions, child separations), and the customer-update forms that link family members to a central member. Behind the MX dashboard, together with [`helpdesk.md`](helpdesk.md).

People here are **partners** (`DIM_PARTNERS`, Odoo contacts; catalog in [`shared.md`](shared.md)), not app members. A *central* member is the primary membership holder; family members hang off a central member.

## Which table answers what

| Question | Table | Grain |
|---|---|---|
| Leads, pipeline stage, referral funnel milestones, sales-cycle length | `FACT_LEADS` | one CRM lead |
| Members by type, signed contracts, membership-card stage, referrals, tags | `DIM_PARTNERS` | one partner |
| Order totals and status | `FACT_SALE_ORDERS` | one sale order |
| What was sold: product, quantity, line value | `FACT_SALE_ORDER_LINE` | one order line |
| Family-update forms and their approval stage | `FACT_CUSTOMER_UPDATE_BRIDGE` | one bridge record (member ↔ central member) |

## Join map

```
FACT_LEADS
  .STAGE_ID   -> DIM_CRM_STAGES.STAGE_SK      .TEAM_ID -> DIM_CRM_TEAM.TEAM_SK
  .PARTNER_ID -> DIM_PARTNERS.PARTNER_SK      .COMPANY_ID -> DIM_COMPANIES.COMPANY_SK
  .CREATED_BY / .UPDATED_BY -> DIM_USERS.USER_SK
  .CREATED_AT, .REFERRAL_ACCEPTED_DATE, .DOWN_PAYMENT_DONE_DATE, .REFERRAL_MEMBERSHIP_FINALIZED_DATE -> DIM_DATE.DATE_KEY
FACT_SALE_ORDERS
  .PARTNER_ID -> DIM_PARTNERS.PARTNER_SK      .STATE_ID -> DIM_LINE_STATES.STATE_SK (1 sale, 2 draft, 3 cancel, 4 sent)
  .SALE_ORDER_TEMPLATE_ID -> DIM_SALE_ORDER_TEMPLATES.TEMPLATE_SK
  .DATE_ORDER, .CREATED_AT -> DIM_DATE.DATE_KEY
FACT_SALE_ORDER_LINE
  .ORDER_ID   =  FACT_SALE_ORDERS.ORDER_ID    (natural Odoo order id on both sides)
  .PRODUCT_ID -> DIM_ODOO_PRODUCTS.PRODUCT_SK .STATE_ID -> DIM_LINE_STATES.STATE_SK
  .DATE_ORDER -> DIM_DATE.DATE_KEY
FACT_CUSTOMER_UPDATE_BRIDGE
  .PARTNER_ID / .CENTRAL_PARTNER_ID -> DIM_PARTNERS.PARTNER_SK
  .BRIDGE_ID  -> DIM_MEMBER_BRIDGE_TYPES.BRIDGE_SK (1 new_member, 2 central, 3 family_member)
  .STAGE_ID   -> DIM_CUSTOMER_UPDATE_STAGES.STAGE_SK (New, In Progress, Confirmed, Rejected)
  .CREATED_AT -> DIM_DATE.DATE_KEY
DIM_PARTNERS date columns: .PARTNER_CREATED_AT INT key, .CARD_STAGE_LAST_UPDATE INT key, .MEMBERSHIP_DATE DATE
```

A sale order line reaches its customer through the order: `FACT_SALE_ORDER_LINE → FACT_SALE_ORDERS → DIM_PARTNERS`.

## Metrics

Aliases: `l` = `FACT_LEADS`, `p` = `DIM_PARTNERS`, `so` = `FACT_SALE_ORDERS`, `sl` = `FACT_SALE_ORDER_LINE`, `pr` = `DIM_ODOO_PRODUCTS`, `cb` = `FACT_CUSTOMER_UPDATE_BRIDGE`. Each metric is dated by the column in its definition.

| Metric | Definition | SQL expression |
|---|---|---|
| Leads Count | Leads created, by `l.CREATED_AT` | `COUNT(l.ID)` |
| Stage Count | Leads per pipeline stage | `COUNT(*)` grouped by `DIM_CRM_STAGES.NAME` |
| Count referral_accepted | Leads whose referral was accepted, by `REFERRAL_ACCEPTED_DATE` | `COUNT(l.REFERRAL_ACCEPTED_DATE)` |
| Count downpayment_done | Leads with a down payment, by `DOWN_PAYMENT_DONE_DATE` | `COUNT(l.DOWN_PAYMENT_DONE_DATE)` |
| Count membership_finalized | Leads finalized into a membership, by `REFERRAL_MEMBERSHIP_FINALIZED_DATE` | `COUNT(l.REFERRAL_MEMBERSHIP_FINALIZED_DATE)` |
| Sales Pipeline Velocity (Avg Days) | Mean days from lead creation to down payment | `AVG(DATEDIFF(day, created, down_payment))` on leads with both dates |
| Sales Cycle Length (median days) | Median days: creation → accepted, accepted → down payment, down payment → finalized; negative gaps count as 0 | `MEDIAN(GREATEST(DATEDIFF(day, a, b), 0))` |
| Central Members | Central partners, by `p.PARTNER_CREATED_AT` | `COUNT(p.PARTNER_ID)` where `p.MEMBERSHIP_TYPE ILIKE 'central'` |
| Signed Contracts (Finalization) | Partners with a membership date, by `p.MEMBERSHIP_DATE` | `COUNT(p.MEMBERSHIP_DATE)` |
| Confirmed Central Members Over Total Centrals | Signed share of central members | Signed Contracts / Central Members |
| Count Contact Id (cards delivered) | Central partners whose card stage is Delivered, by `p.CARD_STAGE_LAST_UPDATE` | `COUNT(DISTINCT p.PARTNER_ID)` where central and `p.CONTACT_STAGE_NAME ILIKE 'Delivered'` |
| No of referrers | Partners who referred someone, by `p.PARTNER_CREATED_AT` | `COUNT_IF(p.REFERRER_COUNT > 0)` |
| Number of referrals per referring member | Family referrals per referring central partner | `ROUND(SUM(p.REFERRER_COUNT_FAMILY) / NULLIF(COUNT(*), 0))` where central and `p.REFERRER_COUNT_FAMILY > 0` |
| Total Bracelets Sold | Confirmed bracelet lines, by `sl.DATE_ORDER` | `COUNT(DISTINCT sl.ID)` where `sl.STATE_ID = 1 AND pr.CATEGORY_NAME ILIKE 'ID Bracelet' AND pr.NAME NOT ILIKE 'ID Card'` |
| Total Added Parents | Parent-addition quantity on sale or draft lines | `SUM(sl.PRODUCT_UOM_QTY)` where `sl.STATE_ID IN (1, 2) AND pr.NAME ILIKE 'Parent Member Addition'` |
| Total Added Parents Revenue | Value of those lines | `SUM(sl.PRICE_TOTAL)` under the same filter |
| Total Child Separation | Child-separation lines, sale or draft | `COUNT(*)` where `sl.STATE_ID IN (1, 2) AND pr.NAME ILIKE 'Child Separation'` |
| Total Child Separation Revenue | Value of those lines | `SUM(sl.PRICE_TOTAL)` under the same filter |
| Yearly Membership Paid Access | Confirmed orders containing the yearly-fee product | `COUNT(DISTINCT sl.ORDER_ID)` where `sl.STATE_ID = 1 AND pr.NAME ILIKE 'EXpats Yearly membership fees'` |
| Yearly Membership Paid Access Revenue | Value of those lines on confirmed orders | `SUM(sl.PRICE_TOTAL)` where the product matches and `so.STATE_ID = 1` |
| Yearly Membership Free Access | Partners tagged exactly `Yearly Membership Free Access` | `COUNT(*)` where `p.CATEGORY_NAME = 'Yearly Membership Free Access'` |
| Confirmed Forms | Customer-update forms in stage Confirmed, by `cb.CREATED_AT` | `COUNT(*)` joined to `DIM_CUSTOMER_UPDATE_STAGES` where `NAME ILIKE 'Confirmed'` |
| Confirmed Centrals | Confirmed forms that are the central member's own (no parent central) | Confirmed Forms with `cb.CENTRAL_PARTNER_ID IS NULL` |
| Average New or Family per Central | Mean new + family members per central member, plus the central member | `AVG(n) + 1`, `n` = bridge rows with `BRIDGE_ID IN (1, 3)` per `CENTRAL_PARTNER_ID` |

The dashboard's weekly "MX Numbers" tracker is five of these by week-of-month bucket: Finalization = Signed Contracts, Bracelets = Total Bracelets Sold, Yearly Membership Payment = Yearly Membership Paid Access, Parents = Total Added Parents, Separation = Total Child Separation.

The product and tag names in this table are Owest's Odoo names. For another tenant, list `DIM_ODOO_PRODUCTS.NAME` and partner tags first and substitute.

## Reference queries

Sale-order products for a month (bracelets, parents, separations, yearly fees):

```sql
SELECT d.YEAR, d.MONTH,
       COUNT(DISTINCT IFF(sl.STATE_ID = 1 AND pr.CATEGORY_NAME ILIKE 'ID Bracelet' AND pr.NAME NOT ILIKE 'ID Card', sl.ID, NULL)) AS total_bracelets_sold,
       SUM(IFF(sl.STATE_ID IN (1, 2) AND pr.NAME ILIKE 'Parent Member Addition', sl.PRODUCT_UOM_QTY, 0))                       AS total_added_parents,
       SUM(IFF(sl.STATE_ID IN (1, 2) AND pr.NAME ILIKE 'Parent Member Addition', sl.PRICE_TOTAL, 0))                           AS total_added_parents_revenue,
       COUNT_IF(sl.STATE_ID IN (1, 2) AND pr.NAME ILIKE 'Child Separation')                                                    AS total_child_separation,
       SUM(IFF(sl.STATE_ID IN (1, 2) AND pr.NAME ILIKE 'Child Separation', sl.PRICE_TOTAL, 0))                                 AS total_child_separation_revenue,
       COUNT(DISTINCT IFF(sl.STATE_ID = 1 AND pr.NAME ILIKE 'EXpats Yearly membership fees', sl.ORDER_ID, NULL))               AS yearly_membership_paid_access
FROM DATA_WAREHOUSE.FACT_SALE_ORDER_LINE sl
JOIN DATA_WAREHOUSE.DIM_ODOO_PRODUCTS pr ON pr.PRODUCT_SK = sl.PRODUCT_ID
JOIN DATA_WAREHOUSE.DIM_DATE d           ON d.DATE_KEY = sl.DATE_ORDER
GROUP BY d.YEAR, d.MONTH
ORDER BY d.YEAR, d.MONTH;
```

Signed contracts and central members by month:

```sql
WITH signed AS (
    SELECT DATE_TRUNC('month', p.MEMBERSHIP_DATE) AS month_start, COUNT(*) AS signed_contracts
    FROM DATA_WAREHOUSE.DIM_PARTNERS p
    WHERE p.MEMBERSHIP_DATE IS NOT NULL
    GROUP BY 1
), centrals AS (
    SELECT DATE_TRUNC('month', TO_DATE(p.PARTNER_CREATED_AT::varchar, 'YYYYMMDD')) AS month_start, COUNT(*) AS central_members
    FROM DATA_WAREHOUSE.DIM_PARTNERS p
    WHERE p.MEMBERSHIP_TYPE ILIKE 'central'
    GROUP BY 1
)
SELECT COALESCE(s.month_start, c.month_start) AS month_start, s.signed_contracts, c.central_members
FROM signed s
FULL OUTER JOIN centrals c ON c.month_start = s.month_start
ORDER BY month_start;
```

Lead funnel and sales-cycle length:

```sql
SELECT st.NAME AS stage,
       COUNT(*)                                     AS leads,
       COUNT(l.REFERRAL_ACCEPTED_DATE)              AS referral_accepted,
       COUNT(l.DOWN_PAYMENT_DONE_DATE)              AS downpayment_done,
       COUNT(l.REFERRAL_MEMBERSHIP_FINALIZED_DATE)  AS membership_finalized,
       AVG(DATEDIFF(day, TO_DATE(l.CREATED_AT::varchar, 'YYYYMMDD'),
                         TO_DATE(l.DOWN_PAYMENT_DONE_DATE::varchar, 'YYYYMMDD'))) AS pipeline_velocity_days,
       MEDIAN(GREATEST(DATEDIFF(day, TO_DATE(l.CREATED_AT::varchar, 'YYYYMMDD'),
                                     TO_DATE(l.REFERRAL_ACCEPTED_DATE::varchar, 'YYYYMMDD')), 0)) AS median_lead_to_accept_days
FROM DATA_WAREHOUSE.FACT_LEADS l
LEFT JOIN DATA_WAREHOUSE.DIM_CRM_STAGES st ON st.STAGE_SK = l.STAGE_ID
GROUP BY st.NAME
ORDER BY leads DESC;
```

## Traps

- **`MEMBERSHIP_TYPE` is lower case** (`central`, `member`, `other`, `vendor`, `employee`); the dashboard writes `"Central"` because Power BI ignores case. Use `ILIKE`.
- **`CATEGORY_NAME` on `DIM_PARTNERS` is a comma-separated list of tags.** An `=` test finds partners carrying only that tag (what the dashboard does); `ILIKE '%tag%'` finds every partner carrying it. Say which you used.
- **Line state versus order state.** Line metrics filter `sl.STATE_ID`; the yearly-fee revenue metric filters the order's state through `sl.ORDER_ID = so.ORDER_ID`. Draft lines (state 2) count in the parent-addition and child-separation metrics and not in bracelets.
- **Bracelet revenue.** Sum `sl.PRICE_TOTAL` on bracelet lines. The dashboard measure named "Total Braceletes Revenue" sums whole order totals and is not limited to bracelets.
- **Referral milestone dates can be entirely empty** for a tenant that does not run the referral funnel in Odoo CRM; funnel counts are then 0 and cycle lengths NULL.
- **Two dashboard measures are unreliable and have no definition here**: "paying customers" (filters CRM stage ids that the pipeline no longer has) and "ALALMIA_REVENUE" (filters two GL account keys absent from `DIM_ACCOUNTS`). Ask the user for the intended definition before answering either.
- **Partners are not app members.** To connect sales to app activity, bridge `DIM_PARTNERS.PARTNER_ID = DIM_MEMBERS.ODOO_ID`.

<!-- CATALOG:START (generated by scripts/build.py from the dbt yml; edit the yml, not this block) -->
## Table catalog

Schema `DATA_WAREHOUSE`. Row counts are a OWEST_PRODUCTION snapshot (2026-10-11): use them to spot empty tables, not as facts. `[PII]` marks personal data.

### FACT_CUSTOMER_UPDATE_BRIDGE — 4,507 rows

One row per customer-update form in the club's Odoo (customer.update.bridge): a form that adds or links a person to a central member's membership, for example a central member adding a new child (new_member), linking an existing family member (family_member), or the central member's own form (central). Built from the staging customer_update_bridge table, with keys to dim_member_bridge_types, dim_partners, dim_customer_update_stages, dim_companies and dim_users. Rejected and pending forms stay: join dim_customer_update_stages and filter the stage name, e.g. Confirmed for approved links (Confirmed Forms, dated by created_at). Average New or Family per Central counts bridge_id IN (1, 3) rows per central_partner_id, plus one for the central member. Some confirmed forms have no partner_id or central_partner_id, so counts of people can be lower than counts of forms; the table has no amounts. Build: incremental; each run merges forms changed in Odoo since the last run on id.

- `ID` VARCHAR — Key of the form: hash of the Odoo form id. One row per form.
- `BRIDGE_ID` INT — Kind of form (dim_member_bridge_types.bridge_sk): 1 new_member (a new person added under a central member), 2 central (the central member's own form), 3 family_member (an existing contact linked to a central member).
- `CENTRAL_PARTNER_ID` VARCHAR — Central member the person is attached to (dim_partners.partner_sk). Empty on central forms, and on a few new or family forms that were never linked, so add bridge_id = 2 when counting central forms (Confirmed Centrals uses only this column being empty).
- `PARTNER_ID` VARCHAR — Contact the form is about (dim_partners.partner_sk). On new-member forms usually filled only after confirmation, once the contact exists; some confirmed forms still have none.
- `COMPANY_ID` VARCHAR — Company (legal entity) the form belongs to (dim_companies.company_sk).
- `STAGE_ID` VARCHAR — Current approval stage of the form (dim_customer_update_stages.stage_sk), e.g. Draft, Pending Document, pending payment, Confirmed, Rejected. Filter by the stage name.
- `CREATED_BY` VARCHAR — Odoo user who created the form (dim_users.user_sk). Many different creators, which suggests portal or app users create forms (not confirmed). Empty when that user is not in dim_users.
- `UPDATED_BY` VARCHAR — Odoo user who last changed the form (dim_users.user_sk). Empty when that user is not in dim_users.
- `CREATED_AT` INT — Day the form was created in Odoo (YYYYMMDD; dim_date.date_key). Dates the Confirmed Forms metric.
- `INSERT_DATE` TIMESTAMP_TZ — When the form was last changed in Odoo (Odoo write_date, Cairo time), e.g. moved to a new stage; not a load time despite the name. Drives the incremental load.

### FACT_LEADS — 54 rows

One row per CRM lead or opportunity in the club's Odoo (crm.lead), for example a family interested in buying a membership, followed from first contact to membership finalized. Built from the staging crm_lead table, with keys to dim_crm_stages, dim_crm_team, dim_partners, dim_companies and dim_users. Count rows for Leads Count (dated by created_at) and count the non-empty funnel dates (referral accepted, down payment done, membership finalized), each dated by its own column, for the funnel metrics; the stage is the current one only, with no history, and the table has no amounts. Lost leads are archived in Odoo and the loader skips archived records, so they are missing or still sit in their last open stage: open pipeline counts include some lost leads and a lost rate cannot be computed. Funnel dates can be out of order; compute day gaps with DATEDIFF on TO_DATE(key::varchar, 'YYYYMMDD'), never by subtracting the integers. Build: incremental; each run merges leads changed in Odoo since the last run on id, and leads deleted or archived in Odoo are never removed.

- `ID` VARCHAR — Key of the lead: hash of the Odoo lead id. One row per lead; count it for Leads Count.
- `STAGE_ID` VARCHAR — Pipeline stage the lead is in now (dim_crm_stages.stage_sk). Current stage only; lost leads may still show their last open stage.
- `TEAM_ID` VARCHAR — Sales team handling the lead (dim_crm_team.team_sk).
- `PARTNER_ID` VARCHAR — Customer contact linked to the lead (dim_partners.partner_sk). Empty until a contact is created or linked.
- `COMPANY_ID` VARCHAR — Company (legal entity) the lead belongs to (dim_companies.company_sk). Can be empty.
- `REFERRAL_ACCEPTED_DATE` INT — Day the referral behind the lead was accepted, the first funnel milestone (YYYYMMDD; dim_date.date_key). Custom Odoo field (meaning not confirmed). Empty if not reached; Count referral_accepted counts the non-empty values.
- `DOWN_PAYMENT_DONE_DATE` INT — Day the prospect paid the membership down payment (YYYYMMDD; dim_date.date_key). Empty if not reached; Count downpayment_done counts the non-empty values, and Sales Pipeline Velocity measures created_at to this day. Can be earlier than referral_accepted_date.
- `REFERRAL_MEMBERSHIP_FINALIZED_DATE` INT — Day the membership was finalized, the last funnel milestone (YYYYMMDD; dim_date.date_key). Empty if not reached; Count membership_finalized counts the non-empty values. Can be earlier than down_payment_done_date.
- `TYPE` VARCHAR — lead (not yet qualified) or opportunity (qualified and in the sales pipeline).
- `CREATED_BY` VARCHAR — Odoo user who created the lead (dim_users.user_sk). Often empty: the user is not in dim_users, usually because it is archived in Odoo (archived users are not loaded).
- `UPDATED_BY` VARCHAR — Odoo user who last changed the lead (dim_users.user_sk). Empty when that user is not in dim_users.
- `CREATED_AT` INT — Day the lead was created in Odoo (YYYYMMDD; dim_date.date_key). Dates Leads Count and starts the sales-cycle measures.
- `INSERT_DATE` TIMESTAMP_TZ — When the lead was last changed in Odoo (Odoo write_date, Cairo time), despite the name; not a load time. Drives the incremental load.

### FACT_SALE_ORDERS — 541 rows

One row per sale order or quotation in the club's Odoo (sale.order), mostly membership and member-service sales (MX), for example a membership down payment, a parent member addition, a guest ticket, a car tag, a camp or a monthly subscription. Built from the staging sale_order table, with keys to dim_partners, dim_companies, dim_line_states, dim_sale_order_templates and dim_users. Filter state_id = 1 (sale, confirmed) for sales: quotations and cancelled orders stay. amount_total is safe to SUM across orders, but not after joining to the lines; what was sold is in fact_sale_order_line, joined on order_id (the Odoo order id on both sides, not id). Columns named *_id hold the dimensions' surrogate keys even though named _id (partner_id holds dim_partners.partner_sk), except order_id. Build: incremental; each run merges orders changed in Odoo since the last run on id, and orders deleted in Odoo are never removed.

- `ID` VARCHAR — Key of the order: hash of the Odoo order id. Not the join key for the lines (use order_id).
- `ORDER_ID` INT — Odoo id of the order. fact_sale_order_line.order_id holds the same id.
- `PARTNER_ID` VARCHAR — Customer the order is for (dim_partners.partner_sk). Holds the surrogate key despite the name.
- `COMPANY_ID` VARCHAR — Company (legal entity) making the sale (dim_companies.company_sk).
- `AMOUNT_TOTAL` FLOAT — Order total including tax, after discounts, in local currency; keeps decimals. Safe to SUM across orders (filter state_id = 1), not after joining to lines. Can differ slightly from the sum of its lines, which are rounded to whole units.
- `DATE_ORDER` INT — Order day (YYYYMMDD; dim_date.date_key): the day the quotation was created, replaced by the confirmation day once the order is confirmed. Use it to date sales.
- `SALE_ORDER_TEMPLATE_ID` VARCHAR — Quotation template the order was started from (dim_sale_order_templates.template_sk), e.g. Down Payment or Car Tag. Empty when no template was used, and also when the template is missing from dim_sale_order_templates.
- `STATE_ID` INT — Order status (dim_line_states.state_sk): 1 sale (confirmed order), 2 draft (quotation), 3 cancel, 4 sent (quotation sent to the customer). Use 1 for sales.
- `IS_SUBSCRIPTION` INT — 1 for a recurring subscription order; empty otherwise (never 0).
- `CREATED_BY` VARCHAR — Odoo user who created the order (dim_users.user_sk). Often empty: the user is not in dim_users, usually because it is archived in Odoo (archived users are not loaded).
- `UPDATED_BY` VARCHAR — Odoo user who last changed the order (dim_users.user_sk). Empty when that user is not in dim_users.
- `CREATED_AT` INT — Day the order was created in Odoo (YYYYMMDD; dim_date.date_key). Use date_order to date sales.
- `INSERT_DATE` TIMESTAMP_TZ — When the order was last changed in Odoo (Odoo write_date, Cairo time), despite the name; not a load time. Drives the incremental load.

### FACT_SALE_ORDER_LINE — 846 rows

One row per product line on an Odoo sale order (sale.order.line), for example one Parent Member Addition or one ID bracelet on a membership order. Built from the staging sale_order_line table, with the product key from dim_odoo_products and the order date copied from the parent order. Join order_id to fact_sale_orders.order_id (the Odoo order id on both sides, not fact_sale_orders.id) for the customer and the order status. The MX line metrics filter the product name in dim_odoo_products and state_id: 1 (sale) for bracelets and yearly fees, 1 or 2 (sale or draft) for parent additions and child separations; yearly-fee revenue uses the order's state instead, and a few lines carry a state different from their order. price_total, price_subtotal and product_uom_qty are safe to SUM; prices are rounded to whole units, so line totals can differ slightly from the order's amount_total, and lines deleted in Odoo are not removed. Build: incremental; each run merges lines changed in Odoo, or whose order changed, since the last run on id.

- `ID` VARCHAR — Key of the line: hash of the Odoo order line id. One row per line.
- `ORDER_ID` INT — Sale order the line belongs to: the Odoo order id, matching fact_sale_orders.order_id (natural id on both sides, not fact_sale_orders.id).
- `PRODUCT_ID` VARCHAR — Product sold (dim_odoo_products.product_sk). Empty on lines without a product (e.g. section or note lines) and when the product is archived in Odoo (archived products are not loaded).
- `PRICE_SUBTOTAL` FLOAT — Line amount before tax, after discount, in local currency, rounded to whole units. Safe to SUM.
- `PRICE_TOTAL` FLOAT — Line amount including tax, after discount, in local currency, rounded to whole units. Safe to SUM; the revenue amount of the MX line metrics (e.g. Total Added Parents Revenue).
- `PRODUCT_UOM_QTY` FLOAT — Quantity ordered. Safe to SUM; Total Added Parents sums it.
- `STATE_ID` INT — Line status copied from the order (dim_line_states.state_sk): 1 sale, 2 draft, 3 cancel, 4 sent. A few lines differ from their order; for the order's status use fact_sale_orders.state_id.
- `DATE_ORDER` INT — Order day of the parent order (YYYYMMDD; dim_date.date_key): the quotation day, or the confirmation day once confirmed. Dates the MX line metrics.
- `CREATED_BY` VARCHAR — Odoo user who created the line (dim_users.user_sk). Empty when that user is not in dim_users, usually an archived Odoo user.
- `UPDATED_BY` VARCHAR — Odoo user who last changed the line (dim_users.user_sk). Empty when that user is not in dim_users.
- `CREATED_AT` INT — Day the line was created in Odoo (YYYYMMDD; dim_date.date_key). Use date_order to date sales.
- `INSERT_DATE` TIMESTAMP_TZ — When the line was last changed in Odoo (Odoo write_date, Cairo time), despite the name; not a load time. Drives the incremental load.

### DIM_CRM_STAGES — 8 rows

One row per stage of the CRM sales pipeline in the club's Odoo (crm.stage), for example New, Interested, Downpayment Done or Membership Finalized. Built from the staging crm_stage table. fact_leads.stage_id holds stage_sk; group leads by name for the Stage Count metric. Names differ per club, so read them first, and the same name can exist on two stages (shared and team-specific): group by name to combine them, by stage_sk to keep them apart. Stages of retired pipelines stay, sometimes under a team used as an archive, and there is no Lost stage because lost leads are archived in Odoo and not loaded. Build: incremental; each run merges stages changed in Odoo since the last run on stage_sk.

- `STAGE_SK` VARCHAR — Key of the stage: hash of the Odoo stage id. fact_leads.stage_id holds this value.
- `STAGE_ID` INT — Odoo id of the stage.
- `NAME` VARCHAR — Stage name as shown in the CRM pipeline, e.g. New, Interested, Downpayment Done, Membership Finalized. The same name can exist on two stages.
- `TEAM_ID` INT — Sales team that uses this stage (dim_crm_team.team_id, the Odoo id, not team_sk). Empty = shared by all teams.
- `CREATED_BY` INT — Odoo user who created the stage (dim_users.user_id, the Odoo id).
- `UPDATED_BY` INT — Odoo user who last changed the stage (dim_users.user_id, the Odoo id).
- `CREATED_AT` TIMESTAMP_TZ — When the stage was created in Odoo (Cairo time).
- `UPDATED_AT` TIMESTAMP_TZ — When the stage was last changed in Odoo (Cairo time). Drives the incremental load.

### DIM_CRM_TEAM — 6 rows

One row per sales team in the club's Odoo (crm.team), for example the membership sales team, a sports team, a marketing team or the Point of Sale team of the club shop. Built from the staging crm_team table; archived teams are not loaded. fact_leads.team_id and fact_journal_items.team_id hold team_sk (a journal item takes the team of its journal entry), so this splits leads and ledger lines by team. user_id and company_id are natural Odoo ids, not warehouse keys. Build: incremental; each run merges teams changed in Odoo since the last run on team_sk.

- `TEAM_SK` VARCHAR — Key of the team: hash of the Odoo team id. fact_leads.team_id and fact_journal_items.team_id hold this value.
- `TEAM_ID` INT — Odoo id of the team. dim_crm_stages.team_id holds this id.
- `NAME` VARCHAR — Team name, e.g. the membership sales team or a shop's Point of Sale team.
- `USER_ID` INT — Team leader (dim_users.user_id, the Odoo id, not user_sk). Empty if none is set.
- `COMPANY_ID` INT — Company of the team (dim_companies.company_id, the Odoo id, not company_sk). Empty = available to all companies.
- `CREATED_BY` INT — Odoo user who created the team (dim_users.user_id, the Odoo id).
- `UPDATED_BY` INT — Odoo user who last changed the team (dim_users.user_id, the Odoo id).
- `CREATED_AT` TIMESTAMP_TZ — When the team was created in Odoo (Cairo time).
- `UPDATED_AT` TIMESTAMP_TZ — When the team was last changed in Odoo (Cairo time). Drives the incremental load.

### DIM_CUSTOMER_UPDATE_STAGES — 4 rows

One row per approval stage of the customer-update forms in the club's Odoo (customer.bridge.stage), for example Draft, Pending Document, pending payment, Confirmed or Rejected. Built from the staging customer_bridge_stage table. fact_customer_update_bridge.stage_id holds stage_sk; the Confirmed Forms metric filters name ILIKE 'Confirmed'. Names differ per club (one may use Draft where another uses New) and stages added later have no underlying state, so filter by name after reading the list. Build: incremental; each run merges stages changed in Odoo since the last run on stage_sk.

- `STAGE_SK` VARCHAR — Key of the stage: hash of the Odoo stage id. fact_customer_update_bridge.stage_id holds this value.
- `STAGE_ID` INT — Odoo id of the stage.
- `NAME` VARCHAR — Stage name shown to staff, e.g. Draft, In Progress, Pending Document, pending payment, Pending Cases, Confirmed, Rejected. Capitalisation is not consistent: match with ILIKE.
- `STATE` VARCHAR — Fixed status behind the stage: draft, in_progress, confirmed or rejected. Empty for stages added later, such as the pending ones: use name for those.
- `CREATED_BY` INT — Odoo user who created the stage (dim_users.user_id, the Odoo id).
- `UPDATED_BY` INT — Odoo user who last changed the stage (dim_users.user_id, the Odoo id).
- `CREATED_AT` TIMESTAMP_TZ — When the stage was created in Odoo (Cairo time).
- `UPDATED_AT` TIMESTAMP_TZ — When the stage was last changed in Odoo (Cairo time). Drives the incremental load.

### DIM_SALE_ORDER_TEMPLATES — 1 rows

One row per quotation template in the club's Odoo (sale.order.template): a ready-made order type staff start a sale from, for example Down Payment, Car Tag, Nanny Addition, a camp or a monthly subscription. Built from the staging sale_order_template table; archived templates are not loaded. fact_sale_orders.sale_order_template_id holds template_sk, so this groups orders by kind of sale. Templates with no last-change date in Odoo never pass the incremental filter and are missing here, so their orders show an empty template until the table is rebuilt. The flags are 1 or empty (never 0), and company_id is the natural Odoo company id. Build: incremental; each run merges templates changed in Odoo since the last run on template_sk.

- `TEMPLATE_SK` VARCHAR — Key of the template: hash of the Odoo template id. fact_sale_orders.sale_order_template_id holds this value.
- `TEMPLATE_ID` INT — Odoo id of the template.
- `NAME` VARCHAR — Template name, e.g. Down Payment, Car Tag, Nanny Addition.
- `DURATION_UNIT` VARCHAR — Unit of duration_value: week, month or year (assumed Odoo subscription duration; not fully confirmed).
- `DURATION_VALUE` INT — Length of a subscription made from this template, in duration_unit. Only meaningful on subscription templates: Odoo keeps a default of 1 on the others, and it is ignored when is_unlimited = 1.
- `COMPANY_ID` INT — Company the template belongs to (dim_companies.company_id, the Odoo id, not company_sk). Empty = all companies.
- `IS_KIN` INT — Custom flag, 1 or empty (meaning not confirmed). Not set on the KIN-named templates.
- `IS_SUBSCRIPTION` INT — 1 when orders from this template are recurring subscriptions; empty otherwise (never 0).
- `IS_UNLIMITED` INT — 1 when a subscription from this template runs until stopped, with no end date; empty otherwise (never 0).
- `NUMBER_OF_DAYS` INT — Quotation validity in days: a quotation from this template expires this many days after it is created; 0 = no expiry (assumed standard Odoo validity, not confirmed).
- `CREATED_BY` INT — Odoo user who created the template (dim_users.user_id, the Odoo id).
- `UPDATED_BY` INT — Odoo user who last changed the template (dim_users.user_id, the Odoo id).
- `CREATED_AT` TIMESTAMP_TZ — When the template was created in Odoo (Cairo time).
- `UPDATED_AT` TIMESTAMP_TZ — When the template was last changed in Odoo (Cairo time). Drives the incremental load; templates without it never load.
<!-- CATALOG:END -->
