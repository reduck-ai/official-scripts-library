# Download Surfshark receipt

Automatically download Surfshark receipt on surfshark.com. Download the receipt PDF of one Surfshark order.

- Site: surfshark.com
- Address: `reduck/surfshark.com/download_invoice`
- Updated: 2026-12-01 (v3)
- Author: Reduck AI (reduck)

## About

Use it to collect receipts for your expenses. Give it the order id. It saves the PDF and gives you its file name and where it is. It needs a browser signed in to Surfshark.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/surfshark.com/download_invoice`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/surfshark.com/download_invoice
```

## Input

- `id` (string, required): Order id from surfshark.com/list_invoices.

## Output

- `filename` (string, required)
- `url` (string | null, optional)
- `path` (string | null, optional)

## FAQ

### What does "Download Surfshark receipt" do?

Download the receipt PDF of one Surfshark order by its order id. Returns the saved file's name, and its path on the machine running the browser (or a url when the file is not on that machine). Requires login.

### How do I automatically download Surfshark receipt on surfshark.com?

Ask an AI agent connected to Reduck to run reduck/surfshark.com/download_invoice, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/surfshark.com/download_invoice

### Is there a surfshark.com API to download Surfshark receipt?

You do not need one. "Download Surfshark receipt" drives the real surfshark.com pages in a browser, so it works whether or not surfshark.com offers an API for this.

### What information do I need to provide?

Required: id.

### What does it return?

It returns url, path, filename.

### Do I need to be logged in to surfshark.com?

Yes. It acts as you on surfshark.com: in your browser it reuses your session, and on a cloud browser it loads your Auth session cookies for surfshark.com.

### Does it change anything on surfshark.com, or only read data?

It only reads. It looks things up on surfshark.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/surfshark.com/download_invoice, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/surfshark.com/download_invoice

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/surfshark.com/download_invoice
