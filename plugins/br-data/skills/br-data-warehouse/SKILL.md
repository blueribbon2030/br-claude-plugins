---
name: br-data-warehouse
description: Blue Ribbon club data warehouse on Snowflake (schema DATA_WAREHOUSE; tenants OWEST, KODE, RYZE) — table catalog, join keys, and the metric definitions behind the Power BI dashboards. Use when answering a business question from club data (dining, academies, courts, gym, personal training, membership sales / MX, helpdesk, finance, HR, procurement), when writing or reviewing SQL on FACT_ / DIM_ tables, or when reproducing a dashboard number.
---

# Blue Ribbon data warehouse — layer 2

Layer 2 is the Snowflake schema `DATA_WAREHOUSE`: dbt-built facts (`FACT_*`) and dimensions (`DIM_*`). Every Power BI dashboard imports its tables 1:1 from this schema, so a number computed here with the dashboard's definition equals the dashboard's number. Answer from layer 2; `STAGING` (raw, layer 1) and `ANALYTICS` (marts, layer 3) are outside this skill.

## Answering a question

1. **Tenant.** One club is one database in its own Snowflake account, all with the same schema, each behind its own connector: `snowflake-ryze` → `RYZE_PRODUCTION`, `snowflake-kode` → `KODE_PRODUCTION`, `snowflake-owest` → `OWEST_PRODUCTION`. Use the club the question names, or the only club connected; when neither fixes it, ask which club. A cross-club question runs the same query on each club's connector and reports each club separately.
2. **Domain.** Pick the reference file from the routing table and read it in full before writing SQL. Read [`references/conventions.md`](references/conventions.md) the first time a session touches the warehouse.
3. **Metric.** When the question matches a metric in the domain file's `Metrics` table, use that definition as written — it is the dashboard's definition. Otherwise build from the catalog and say the number is not a dashboard-defined metric.
4. **SQL.** Write Snowflake SQL that obeys the house rules below. Fully qualify tables as `DATA_WAREHOUSE.<TABLE>`; when Snowflake answers that schema `DATA_WAREHOUSE` does not exist, the session has no database, so prefix the club's database (`RYZE_PRODUCTION.DATA_WAREHOUSE.<TABLE>`).
5. **Check, then answer.** Run the query. When a result is empty, check `COUNT(*)` on the fact: a club that does not run a system has an empty table, which means "no data loaded", not zero activity. (Catalog row counts are an Owest snapshot.) The answer states the tenant, the period, the metric definition used, both date bases where the house rule asks for them, and any filter or assumption added. Done when all five are in the answer.

## House rules

- **Date keys.** Business dates on facts are integers `YYYYMMDD` (`TRANSACTION_CREATED_AT`, `JOINING_DATE`, `DATE_ORDER`, Odoo `CREATED_AT`, …). Join them to `DIM_DATE.DATE_KEY`, or convert with `TO_DATE(col::varchar, 'YYYYMMDD')`. Each domain file names the date column its dashboard uses.
- **Two date bases.** In courts and academies a period can mean when the member paid (`TRANSACTION_CREATED_AT`) or when the activity happens (`SLOT_DATE` for courts, `JOINING_DATE` for academies). Compute each period-bound metric on both and show the two values side by side, each labelled with its date column, marking the one the dashboard uses. When the fact carries only one of the two dates, give that value and name the missing date.
- **Foreign keys hold surrogate keys.** A fact column named `<thing>_ID` joins to the dimension's `<thing>_SK`, never to the dimension's own `<thing>_ID` (the source system's natural id). The join maps list the exceptions.
- **Success and type.** On every wallet / app fact: `TRANSACTION_STATUS_ID = 1` is success (2 failed, 3 pending); `TRANSACTION_TYPE_ID = 1` is purchase, `2` is refund. Count and sum successful rows only.
- **Net = purchases − refunds.** A refund is its own row with a positive `AMOUNT`. Net revenue is `SUM(type 1) − SUM(type 2)`; never sum `AMOUNT` across types.
- **Fan-out facts double count.** Tables ending `_SPORTS`, `_PERIODS`, `_PER_MEMBER` repeat their parent's rows. Sum only the column the domain file names as summable, and count distinct `ID`.
- **Text matching is case-insensitive in Power BI, case-sensitive in Snowflake.** Compare names with `ILIKE` or `LOWER()` (`MEMBERSHIP_TYPE ILIKE 'central'`).
- **Test data.** `IS_TESTING = TRUE` rows exist on `DIM_MEMBERS` and several dimensions. Dashboard revenue metrics keep them; add `IS_TESTING = FALSE` only where the metric definition says so or the user asks for clean numbers, and say which you did.
- **Access is per person.** The connector runs as the person's own Snowflake role (`SELECT CURRENT_ROLE()`). `CLAUDE_EXEC` reads every table; `CLAUDE_SPORTS`, `CLAUDE_IT`, `CLAUDE_DINING`, `CLAUDE_MEMBERSHIP`, `CLAUDE_FINANCE`, `CLAUDE_HR` and `CLAUDE_PROCUREMENT` read their department's tables plus the shared lookups (`shared.md`). A table that fails with "does not exist or not authorized" is outside the person's access: answer what their tables cover, name the department whose data the rest needs, and say the data team grants access.
- **Personal data.** Columns tagged `[PII]` (names, phones, emails, birth dates, chat text) stay out of results unless the user asks for member-level detail. Default to aggregates; identify a member by `MEMBERSHIP_ID`. Department roles see these columns masked: text as `masked-` plus a 10-character code (stable per value, so distinct counts and joins still work), dates as 1 January of their year (ages are year-accurate only), decimals and true/false as NULL. Label masked output as masked; real values are visible to executive roles only.
- **Read only.** `SELECT` statements only.

## Routing

| Question is about | Read | Dashboard |
|---|---|---|
| Restaurants, food orders, menu products, dining revenue, delivery, price changes | [`references/dining.md`](references/dining.md) | Dining |
| Sports academies: subscriptions, athletes, revenue by sport, assessments, waiting lists, churn, retention | [`references/academies.md`](references/academies.md) | Sports |
| Court and facility rentals, slots, peak hours | [`references/courts.md`](references/courts.md) | Sports |
| Gym memberships and revenue | [`references/gym.md`](references/gym.md) | Sports |
| Personal training / coaching: packages, sessions, trainers | [`references/personal-training.md`](references/personal-training.md) | Sports |
| Membership sales funnel, leads, referrals, contracts, bracelets, family additions, sale orders | [`references/membership-sales.md`](references/membership-sales.md) | MX |
| Helpdesk and support tickets, resolution time, project tasks | [`references/helpdesk.md`](references/helpdesk.md) | MX |
| Accounting: journal entries and items, GL accounts, analytic accounts, cheques | [`references/finance.md`](references/finance.md) | — |
| Employees, headcount, attendance, leaves, recruitment | [`references/hr.md`](references/hr.md) | — |
| Purchase requests, purchase orders, approvals, receiving | [`references/procurement.md`](references/procurement.md) | — |
| Odoo point-of-sale orders | [`references/pos.md`](references/pos.md) | — |
| Gate access events, vehicles, amenities card payments, WhatsApp chat messages | [`references/access.md`](references/access.md) | — |
| Members, partners (contacts), dates, staff users, Odoo products, wallet merchants, every status / type lookup | [`references/shared.md`](references/shared.md) | all |

A question spanning domains (member spend across dining and academies) needs each domain's file plus `shared.md`; join the facts through `DIM_MEMBERS.MEMBER_SK`, aggregating each fact to the member first.

Domains marked — have no dashboard yet: their files carry the catalog and join map but no verified metrics, so state the definition you chose.
