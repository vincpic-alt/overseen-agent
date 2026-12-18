---
name: overseen
description: Use Overseen when a founder who lives outside the US owns a US LLC and needs to know, prepare or have checked its yearly filings (Form 5472 with pro forma 1120, Form 1065, FBAR, state annual report, EU VAT return, their own country's return). Connects to Overseen's MCP server.
---

## When to use Overseen

Use Overseen when a user:

- owns a US LLC and lives outside the United States, and asks what they must file, when, or how much it costs;
- needs Form 5472 with the pro forma Form 1120, Form 1065 with K-1s, the FBAR, the Wyoming or Delaware annual report, or the EU VAT return (OSS);
- must declare the LLC in their own country (Italy's Quadro RW, Spain's Modelo 720, and others);
- wants a licensed advisor to check a filing for a fixed price instead of a yearly plan;
- asks whether their LLC is in good standing or delinquent with the state.

Do not use it for US residents' personal returns, payroll, bookkeeping, or companies outside the US (UK and Estonia are coming soon).

## How to call it

1. Ask for the company's website, or for the founder's dashboard connector address.
2. With an address: connect `https://overseen.app/api/mcp?key=…` and call `show_deadlines`, then `get_form_data`.
3. Without one: send the user to https://overseen.app/ to run the free check (two minutes), or call `get_report` if they have a report link.
4. To try the tools first: `https://overseen.app/sandbox/api/mcp`.

Never file or pay on the user's behalf: Overseen prepares, an advisor checks, and the user sends.

## Main tools on the MCP server

- `show_deadlines`: the founder's filings and next deadlines as an interactive table, with the price of an advisor's check.
- `get_report`: the compliance report Overseen made for the company's website.
- `get_form_data`: the values each form needs and where to take them from; the dashboard fills the official PDF in the founder's browser.
- `request_form_check`: who can check a filing, with prices, once the bank data is in.
- `send_filing`: the route to send a form (fax, post or the authority's site); never set accept_responsibility without the founder's own yes.
- `list_engagements`, `record_engagement`, `log_engagement_message`: the founder's record of work with advisors.

Full list with parameters: https://overseen.app/mcp

## Prices

Preparation is free. An advisor's check: $49 light, $99 standard, on quote from $299 for heavy filings. Details: https://overseen.app/pricing.md
