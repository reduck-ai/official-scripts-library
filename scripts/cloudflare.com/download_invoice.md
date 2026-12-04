# Download Cloudflare invoice/receipt

Automatically download Cloudflare invoice/receipt on cloudflare.com. Download one Cloudflare invoice or receipt as a PDF.

- Site: cloudflare.com
- Address: `reduck/cloudflare.com/download_invoice`
- Updated: 2026-11-30 (v7)
- Author: Reduck AI (reduck)

## About

Give it the account id and the invoice id from the cloudflare.com list_invoices script. Use it to collect your bills for accounting. You get the file name and where it was saved, or a link when it runs on a managed browser. It needs a browser signed in to Cloudflare.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cloudflare.com/download_invoice`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/download_invoice
```

## Input

- `accountId` (string, required): 32-char account id from cloudflare.com/list_invoices.
- `invoiceId` (string, required): Billing-history entry UUID from cloudflare.com/list_invoices.
- `type` (string, optional): The entry's `type` field from cloudflare.com/list_invoices, e.g. "invoice".

## Output

- `url` (string | null, required): Where to fetch the PDF when the run used a managed browser. Null on the user's own Chrome.
- `path` (string | null, required): Where the PDF was saved in the Downloads folder of the user's own Chrome. Null on a managed browser.
- `filename` (string, required): The saved file name; can end in " (2)" when the same invoice was saved before.

## FAQ

### What does "Download Cloudflare invoice/receipt" do?

Download a single Cloudflare billing-history entry's PDF by accountId + invoiceId (from cloudflare.com/list_invoices). Saves the PDF and returns its filename plus path (own Chrome) or url (managed browser).

### How do I automatically download Cloudflare invoice/receipt on cloudflare.com?

Ask an AI agent connected to Reduck to run reduck/cloudflare.com/download_invoice, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/download_invoice

### Is there a cloudflare.com API to download Cloudflare invoice/receipt?

You do not need one. "Download Cloudflare invoice/receipt" drives the real cloudflare.com pages in a browser, so it works whether or not cloudflare.com offers an API for this.

### What information do I need to provide?

Required: accountId, invoiceId. Optional: type.

### What does it return?

It returns url, path, filename.

### Do I need to be logged in to cloudflare.com?

Yes. It acts as you on cloudflare.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for cloudflare.com.

### Does it change anything on cloudflare.com, or only read data?

It only reads. It looks things up on cloudflare.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cloudflare.com/download_invoice, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cloudflare.com/download_invoice

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cloudflare.com/download_invoice
