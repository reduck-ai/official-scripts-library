# List Hostinger invoices

Automatically list Hostinger invoices on hostinger.com. List your Hostinger invoices with service, payment date and amount.

- Site: hostinger.com
- Address: `reduck/hostinger.com/list_invoices`
- Updated: 2026-12-01 (v8)
- Author: Reduck AI (reduck)

## About

Use it to collect your Hostinger invoices for accounting. It returns the invoice details only, not the PDF files: give a row to the download_invoice script to get the PDF. It reads paid invoices only, not refunds. It needs a browser signed in to Hostinger.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hostinger.com/list_invoices`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hostinger.com/list_invoices
```

## Input

It takes no input.

## Output

- `total` (integer, required)
- `invoices` (array, required)

## FAQ

### What does "List Hostinger invoices" do?

List Hostinger (hPanel) billing invoices from Billing > Payment history. Returns total plus each invoice's payment_id, invoice_id, service, paid_at, amount and paymentSlug — metadata only. Feed a row's paymentSlug to hostinger.com/download_invoice to get that invoice's PDF. Reads the Paid tab only (not Refund history).

### How do I automatically list Hostinger invoices on hostinger.com?

Ask an AI agent connected to Reduck to run reduck/hostinger.com/list_invoices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hostinger.com/list_invoices

### Is there a hostinger.com API to list Hostinger invoices?

You do not need one. "List Hostinger invoices" drives the real hostinger.com pages in a browser, so it works whether or not hostinger.com offers an API for this.

### What information do I need to provide?

Nothing. It takes no input.

### What does it return?

It returns total, invoices.

### Do I need to be logged in to hostinger.com?

Yes. It acts as you on hostinger.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for hostinger.com.

### Does it change anything on hostinger.com, or only read data?

It only reads. It looks things up on hostinger.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hostinger.com/list_invoices, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hostinger.com/list_invoices

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hostinger.com/list_invoices
