# Google Workspace unofficial API: download an invoice PDF or CSV

Automatically download an invoice PDF or CSV on admin.google.com. Download one Google Workspace billing document, as a PDF or a CSV file.

- Site: admin.google.com
- Address: `reduck/admin.google.com/download_invoice`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it with the list_invoices script: give the document's label and the same date range and format you used to list it. You get the file and its name. It needs a browser signed in to the Google Workspace admin console.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/admin.google.com/download_invoice`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/admin.google.com/download_invoice
```

## Input

- `label` (string, required): The exact `label` field from admin.google.com/list_invoices.
- `format` (string, optional): Must match the format used to list this item. Default: CSV.
- `dateRange` (string, optional): Must match the dateRange used to list this item. Default: This year.

## Output

- `filename` (string, required)
- `contentBase64` (string, required)

## FAQ

### What does "Google Workspace unofficial API: download an invoice PDF or CSV" do?

An unofficial Google Workspace API to download billing invoices. Download a single Google Workspace billing document (CSV or PDF) by its line-item label from admin.google.com/list_invoices (pass the same dateRange/format used to list it). Returns the file bytes as base64 plus a filename.

### How do I automatically download an invoice PDF or CSV on admin.google.com?

Ask an AI agent connected to Reduck to run reduck/admin.google.com/download_invoice, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/admin.google.com/download_invoice

### Is there a admin.google.com API to download an invoice PDF or CSV?

You do not need one. "Google Workspace unofficial API: download an invoice PDF or CSV" drives the real admin.google.com pages in a browser, so it works whether or not admin.google.com offers an API for this.

### What information do I need to provide?

Required: label. Optional: format, dateRange.

### What does it return?

It returns filename, contentBase64.

### Do I need to be logged in to admin.google.com?

Yes. It acts as you on admin.google.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for admin.google.com.

### Does it change anything on admin.google.com, or only read data?

It only reads. It looks things up on admin.google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/admin.google.com/download_invoice, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/admin.google.com/download_invoice

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/admin.google.com/download_invoice
