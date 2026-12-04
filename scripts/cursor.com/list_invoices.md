# Cursor — list invoices

Automatically list invoices on cursor.com. List the billing invoices of your Cursor account, with date, amount, status, number and PDF link.

- Site: cursor.com
- Address: `reduck/cursor.com/list_invoices`
- Updated: 2026-11-30 (v11)
- Author: Reduck AI (reduck)

## About

Use it to collect your Cursor invoices for accounting. Only invoices billed through Stripe have a PDF link. An account with no billing gives an empty list. It needs a browser signed in to Cursor.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cursor.com/list_invoices`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cursor.com/list_invoices
```

## Input

It takes no input.

## Output

- `count` (integer, required)
- `invoices` (array, required)

## FAQ

### What does "Cursor — list invoices" do?

List the billing invoices of the Cursor account signed in to this browser. Returns each invoice's date, amount, status and reference (the invoice number Cursor shows), and a direct PDF link when Cursor gives one: invoices billed through Stripe have one, the others have none. An account with no billing gets an empty list.

### How do I automatically list invoices on cursor.com?

Ask an AI agent connected to Reduck to run reduck/cursor.com/list_invoices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cursor.com/list_invoices

### Is there a cursor.com API to list invoices?

You do not need one. "Cursor — list invoices" drives the real cursor.com pages in a browser, so it works whether or not cursor.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns count, invoices.

### Do I need to be logged in to cursor.com?

Yes. It acts as you on cursor.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for cursor.com.

### Does it change anything on cursor.com, or only read data?

It only reads. It looks things up on cursor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cursor.com/list_invoices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cursor.com/list_invoices

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cursor.com/list_invoices
