# List JBL US deals

Automatically list JBL US deals on jbl.com. List the products on sale in JBL's US store (www.jbl.com): the sale pages its menu links (Sale, Holiday Sale, Pro Audio sale, refurbished speakers and headphones). Returns the deals pages in tabs (pass one id back as tab; without it the main Sale page is read), the total the page counts, and one page of products (15, as the store pages them; pass page for the next) with name, product id, variant id, category, URL, price and price before the discount in USD, the deal label (e.g. "Save 33%"), badges and picture. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

- Site: jbl.com
- Address: `reduck/jbl.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbl.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbl.com/list_deals
```

## Input

- `tab` (string, optional): Deals page to read, by its id from tabs (e.g. sale, jbl-holiday-sale, refurbished-speakers). Default: sale.
- `page` (integer, optional): Page of the store's results to read, as its pager numbers them (1 is the first); has_more says if there is a next one.

## Output

- `tab` (string, required): Id of the deals page read.
- `url` (string, required): URL of the page read.
- `page` (integer, required): Page read.
- `tabs` (array, required): The deals pages the store's menu links.
- `deals` (array, required): Products of the page, in page order. Empty when it shows none.
- `total` (integer | null, optional): Number of results the page counts ("517 results").
- `has_more` (boolean, optional): True when the store links a next page.

## FAQ

### What does "List JBL US deals" do?

List the products on sale in JBL's US store (www.jbl.com): the sale pages its menu links (Sale, Holiday Sale, Pro Audio sale, refurbished speakers and headphones). Returns the deals pages in tabs (pass one id back as tab; without it the main Sale page is read), the total the page counts, and one page of products (15, as the store pages them; pass page for the next) with name, product id, variant id, category, URL, price and price before the discount in USD, the deal label (e.g. "Save 33%"), badges and picture. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

### How do I automatically list JBL US deals on jbl.com?

Ask an AI agent connected to Reduck to run reduck/jbl.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/list_deals

### Is there a jbl.com API to list JBL US deals?

You do not need one. "List JBL US deals" drives the real jbl.com pages in a browser, so it works whether or not jbl.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, has_more.

### Do I need to be logged in to jbl.com?

No. It only uses pages of jbl.com that are reachable without signing in.

### Does it change anything on jbl.com, or only read data?

It only reads. It looks things up on jbl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbl.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbl.com/list_deals
