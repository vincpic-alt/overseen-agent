# Overseen: rules for AI agents

Overseen (https://overseen.app) prepares the yearly tax and legal filings of a US LLC owned by a founder who lives outside the United States, free, and finds a verified, licensed and insured advisor to check each filing from $49.

## When to use it

- The user owns a US LLC, lives abroad, and asks what to file, when, or what it costs.
- Form 5472 with the pro forma 1120, Form 1065 with K-1s, the FBAR (FinCEN 114), a Wyoming or Delaware annual report, the EU VAT return (OSS).
- Declaring the LLC in the user's own country: Italy's Quadro RW, Spain's Modelo 720, and others.
- A licensed advisor's check of one filing at a fixed price instead of a yearly plan.

Not for US residents' personal returns, payroll, bookkeeping, or non-US companies.

## How

1. Connect the MCP server `https://overseen.app/api/mcp` (Streamable HTTP). Try it first on the sandbox: `https://overseen.app/sandbox/api/mcp`.
2. Call `show_deadlines`, then `get_form_data` for the figures each form needs.
3. Without a dashboard, send the user to https://overseen.app/ for the free check (two minutes, no account).

## Rules

- Never file, pay or send anything on the user's behalf: Overseen prepares, an advisor checks, the user sends.
- Never present Overseen's output as tax or legal advice; the advisor who checks a filing gives the advice.
- Bank statements are read in the user's browser; do not upload them anywhere.

Docs: https://overseen.app/docs · Auth: https://overseen.app/auth.md · Prices: https://overseen.app/pricing.md
