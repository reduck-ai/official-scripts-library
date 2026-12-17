# List Surfshark invoices/receipts

Automatically list Surfshark invoices/receipts on surfshark.com. List the payment receipts of your Surfshark subscription, with date, amount and status.

- Site: surfshark.com
- Address: `reduck/surfshark.com/list_invoices`
- Updated: 2026-12-01 (v12)
- Author: Reduck AI (reduck)

## About

Use it to collect your VPN receipts for accounting. You get each receipt's id, purchase, date, amount and status, but not the file. Pass a receipt's id to the download_invoice script to get its PDF. It needs a browser signed in to Surfshark.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/surfshark.com/list_invoices`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/surfshark.com/list_invoices
```

## Input

It takes no input.

## Output

- `total` (integer, required)
- `invoices` (array, required)

## FAQ

### What does "List Surfshark invoices/receipts" do?

List Surfshark payment receipts from your account's subscription payments page. Returns total and invoices (id, purchase, date, amount, status) — metadata only. Feed a row's id to surfshark.com/download_invoice to get that receipt's PDF. Works regardless of the account's display language.

### How do I automatically list Surfshark invoices/receipts on surfshark.com?

Ask an AI agent connected to Reduck to run reduck/surfshark.com/list_invoices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/surfshark.com/list_invoices

### Is there a surfshark.com API to list Surfshark invoices/receipts?

You do not need one. "List Surfshark invoices/receipts" drives the real surfshark.com pages in a browser, so it works whether or not surfshark.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns total, invoices.

### Do I need to be logged in to surfshark.com?

Yes. It acts as you on surfshark.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for surfshark.com.

### Does it change anything on surfshark.com, or only read data?

It only reads. It looks things up on surfshark.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/surfshark.com/list_invoices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/surfshark.com/list_invoices

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/surfshark.com/list_invoices
