# Smoke Run

Smoke Run runs a synthetic customer down a website's money path and reports, in dollars, where a step quietly breaks. It walks the real flow a visitor hits, from the landing page and the call to action through the lead form, checkout reachability, the confirmation, and the tracking, then tells you where you are losing money. It is read-only and needs no credentials: it submits no forms, completes no charges, and does not save the report to an account.

**Try it first, no install:** run the [free teardown of your site at getsmokerun.com](https://getsmokerun.com/teardown?utm_source=github-readme&utm_medium=directory&utm_campaign=readme-top). No account needed.

This repo is the agent packaging for Smoke Run: a remote MCP server plus a skill, a rule, and plugin manifests so coding agents can call it the moment they finish building an app.

## What it does

An app can look finished and still drop every order, because a success that never fired throws no error. `run_revenue_check(url)` loads the public site as a visitor, follows the money path, and returns each place revenue is at risk with a conservative dollar figure and a confidence label on every finding. Confirmed means it was reproduced from outside. Likely means it was inferred from the public page. Unverifiable from outside means only a connected check can confirm it, so Smoke Run says that rather than calling the site broken.

## Install

Claude Code, plugin:

```
/plugin marketplace add turleydesigns/smoke-run
/plugin install smoke-run@getsmokerun
```

Claude Code, server only:

```
claude mcp add --transport http smoke-run https://getsmokerun.com/api/mcp
```

Skill only (no install step, anonymous telemetry):

```
npx skills add turleydesigns/smoke-run
```

Cursor: add to `.cursor/mcp.json`

```json
{ "mcpServers": { "smoke-run": { "url": "https://getsmokerun.com/api/mcp" } } }
```

VS Code:

```
code --add-mcp '{"name":"smoke-run","type":"http","url":"https://getsmokerun.com/api/mcp"}'
```

## Use

Ask your agent, after it ships something:

> Run a revenue check on https://my-new-app.com and tell me what is at risk.

## Tools

- `run_revenue_check(url)`. The free, read-only, from-outside teardown. Returns the dollar at risk and findings with a confidence label.
- `get_money_system(url)`. Reads the revenue stack a public site runs on and returns the funnel map. Free and read-only.
- `get_latest_findings(siteUrl)` and `list_checks()`. Read an account history. These need a Smoke Run API key.

## Limits and privacy

The free tools read the public page only. They use no credentials and submit nothing. Without a key the report is not saved to an account; Smoke Run keeps a usage log line (tool, site host, time, success, a one-way hash of the caller) and the second-look review of the findings. A clean result is not a backend audit: reading from outside cannot confirm that an order reached the CRM or the inbox, and Smoke Run labels anything it could not see rather than guessing. Only scan sites you own or are working on. See [getsmokerun.com](https://getsmokerun.com/?utm_source=github-readme&utm_medium=directory&utm_campaign=smokerun-30day) for privacy and terms.

## License

MIT.
