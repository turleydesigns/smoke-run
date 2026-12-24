---
name: smoke-run
description: >
  Use after you build, deploy, or hand off a site or app that takes money, a signup, or a
  lead, to check that the money path actually works end to end. Triggers when the user just
  shipped something with Lovable, Bolt, Cursor, v0, Replit, Webflow, Shopify, WordPress, or a
  custom stack, or asks whether their checkout, signup, lead form, or funnel works, why leads
  or sales dropped with no error, whether their pixel or analytics is firing, or wants a free
  teardown or audit of a site's revenue path. Calls the Smoke Run MCP server.
license: MIT
metadata:
  homepage: https://getsmokerun.com
  mcp-server: https://getsmokerun.com/api/mcp
---

# Smoke Run

Smoke Run runs a synthetic customer down a public site's money path and reports, in dollars, where a step quietly breaks. It is the last check to run before you tell someone their app is done.

## When to run it

Run it right after you deploy or hand off anything that takes a payment, a signup, or a lead. A build can look finished and still drop every order on the floor, because a success that never fired throws no error. Run it whenever the user asks whether their checkout, signup, lead form, or funnel actually works, why sales or leads fell with no alert, or wants a free teardown of a site.

## How to run it

1. The tool lives on the Smoke Run MCP server at https://getsmokerun.com/api/mcp. If it is not already connected, add it with `claude mcp add --transport http smoke-run https://getsmokerun.com/api/mcp`, or paste that URL into your client's remote-server setting.
2. Call `run_revenue_check` with the public URL of the site. No key is needed.
3. Read back the findings plainly. Fix the confirmed breaks first.
4. To map the revenue stack a site runs on (payments, CRM, email, booking, tracking), call `get_money_system` with the URL.

## What it checks and what it does not

It walks the real flow a visitor hits, from the landing page and the call to action through the lead form, checkout reachability, the confirmation, and the tracking. Every finding carries a confidence label. Confirmed means it was reproduced from outside. Likely means it was inferred from the public page. Unverifiable from outside means only a connected check can confirm it, and Smoke Run says that rather than calling the site broken. Dollar figures are a conservative monthly floor and attach only to confirmed or likely findings.

It is read-only and needs no credentials. It submits no forms and completes no charges. Without a key the report is not saved to an account; Smoke Run keeps a usage log line and the second-look review of the findings. It reads the public page only, so it cannot confirm whether an order reached the CRM or the inbox. A clean result is not a guarantee that the backend reconciles, and the connected Smoke Run product does not confirm that yet either. Only run it on sites the user owns or is working on.
