# Blue Ribbon Claude plugins

Private plugin marketplace `blueribbon`, synced into the Blue Ribbon claude.ai organization.

| Plugin | What it gives a stakeholder |
|---|---|
| `br-data` | One Snowflake connector per club (`snowflake-ryze`, `snowflake-kode`, `snowflake-owest`) and the `br-data-warehouse` skill: table catalog, join keys and the Power BI metric definitions. Each person signs in to Snowflake as themselves, so their Snowflake role decides which clubs and departments they see. |

```
.claude-plugin/marketplace.json          marketplace "blueribbon" (must stay at the repo root)
plugins/br-data/
  .claude-plugin/plugin.json             bump "version" on every change
  .mcp.json                              the three club connectors (URL only, no OAuth block)
  skills/br-data-warehouse/              GENERATED: do not edit here
    SKILL.md
    references/*.md
```

## Changing the skill

The skill's source lives in the pipelines repo (`br_pipelines/.claude/skills/br-data-warehouse/`), next to the dbt models it describes. With this repo checked out beside it (`C:\Blue Ribbon Projects\br-claude-plugins`):

1. Edit `SKILL.md` or `references/*.md` there (or the dbt yml, for table and column text).
2. `python .claude/skills/br-data-warehouse/scripts/build.py` from `br_pipelines`. It rewrites `plugins/br-data/skills/br-data-warehouse/` here with `SKILL.md` and `references/` only. Set `BR_PLUGIN_REPO` if this repo lives elsewhere.
3. Bump `version` in `plugins/br-data/.claude-plugin/plugin.json`. Clients cache by version, so an unbumped change may not reach anyone.
4. Commit and push to the default branch. claude.ai syncs from there.

## Adding a club

1. Run `scripts/snowflake/claude_connector_setup.sql` and `claude_users.sql` (pipelines repo) in the club's Snowflake account.
2. Add a server to `plugins/br-data/.mcp.json`: `https://<org>-<account>.snowflakecomputing.com/api/v2/databases/<CLUB>_PRODUCTION/schemas/MCP/mcp-servers/BR_WAREHOUSE`, account in lower case.
3. Add the connector-to-database line in the skill's Tenant step (`SKILL.md`), rebuild, bump, push.
4. Add the org connector (below).

## One-time organization setup (Owner)

1. Organization settings: Skills and Cowork both enabled (plugins need both).
2. Install the Claude GitHub App on `blueribbon2030` with access to this repo (it needs Webhooks read and write).
3. Organization settings > Plugins & skills > Sync from GitHub: `blueribbon2030/br-claude-plugins`, automatic sync on. Make `br-data` available to the people who should have it.
4. Organization settings > Connectors > Add > Custom > Web, once per club:
   - Name: `snowflake-ryze` / `snowflake-kode` / `snowflake-owest` (the skill refers to these names).
   - URL: exactly the URL in `plugins/br-data/.mcp.json`.
   - Use your own OAuth client: the client ID of that account's `CLAUDE_MCP_OAUTH` integration (`claude_connector_setup.sql` section 6 prints it). No secret: the integration is a public client with PKCE.
   - Connector settings cannot be edited after creation; delete and re-add to change one.
5. Each stakeholder: open the plugin's Connectors tab, Connect each club they have a Snowflake user in, and sign in with that user (password + MFA).

Test with one club and one stakeholder before announcing it: the docs do not say how a plugin's bundled connector is matched to the org connector, so confirm the stakeholder sees one connector per club, not two.

## Engineers (Claude Code)

Engineers keep using `br_pipelines/.mcp.json`, which carries the `CLAUDE_CODE_OAUTH` client ID and the localhost callback that Claude Code needs. The plugin's connectors have no OAuth client, so in Claude Code they cannot sign in to Snowflake; use the plugin there for the skill only:

```
/plugin marketplace add blueribbon2030/br-claude-plugins
/plugin install br-data@blueribbon
```

Check a change before pushing: `claude plugin validate plugins/br-data` and `claude plugin validate .claude-plugin/marketplace.json`.
