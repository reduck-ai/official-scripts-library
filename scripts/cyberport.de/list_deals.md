# List cyberport.de deals

Automatically list cyberport.de deals on cyberport.de. List the products the cyberport.de shop (Germany) marks as Sale, through its own Sale filter: the first 20 in the shop's order, optionally narrowed by a search text. Each deal has its article number, name, brand, link (for get-product), price in euros, picture, rating and review count; the total count of Sale products is given. The UVP before the discount is not in this list: get-product gives it. tabs lists the places the script reads (the Sale filter). An empty list means the shop has no Sale product for that text. When cyberport.de refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: cyberport.de
- Address: `reduck/cyberport.de/list_deals`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cyberport.de/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cyberport.de/list_deals
```

## Input

- `tab` (string, optional): The deals place to read, an id from tabs: sale is the shop's Sale filter over all products.
- `query` (string, optional): Only the Sale products that match this search text, e.g. "monitor". Default: all of them.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required)
- `total_results` (integer, required)

## FAQ

### What does "List cyberport.de deals" do?

List the products the cyberport.de shop (Germany) marks as Sale, through its own Sale filter: the first 20 in the shop's order, optionally narrowed by a search text. Each deal has its article number, name, brand, link (for get-product), price in euros, picture, rating and review count; the total count of Sale products is given. The UVP before the discount is not in this list: get-product gives it. tabs lists the places the script reads (the Sale filter). An empty list means the shop has no Sale product for that text. When cyberport.de refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically list cyberport.de deals on cyberport.de?

Ask an AI agent connected to Reduck to run reduck/cyberport.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyberport.de/list_deals

### Is there a cyberport.de API to list cyberport.de deals?

You do not need one. "List cyberport.de deals" drives the real cyberport.de pages in a browser, so it works whether or not cyberport.de offers an API for this.

### What information do I need to provide?

Optional: tab, query.

### What does it return?

It returns tab, url, tabs, deals, currency, total_results.

### Do I need to be logged in to cyberport.de?

No. It only uses pages of cyberport.de that are reachable without signing in.

### Does it change anything on cyberport.de, or only read data?

It only reads. It looks things up on cyberport.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cyberport.de/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cyberport.de/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cyberport.de/list_deals
