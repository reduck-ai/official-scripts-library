# List Harman Kardon US deals

Automatically list Harman Kardon US deals on harmankardon.com. List the products on sale in Harman Kardon's US store (www.harmankardon.com): the deals pages its menu links (its Sale page, which points to the current sales event such as Black Friday, and refurbished speakers). Returns the deals pages in tabs (pass one id back as tab; without it the Sale page is read), the total the page counts, and one page of products (pass page for the next) with name, product id, variant id, category, URL, price and price before the discount in USD, the deal label (e.g. "Save 80%"), badges and picture. A deals page with no product returns deals empty. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

- Site: harmankardon.com
- Address: `reduck/harmankardon.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/harmankardon.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/list_deals
```

## Input

- `tab` (string, optional): Deals page to read, by its id from tabs (e.g. hk-sale, refurbished-speakers). Default: hk-sale, the store's Sale page.
- `page` (integer, optional): Page of the store's results to read (1 is the first); has_more says if there is a next one.

## Output

- `tab` (string, required): Id of the deals page read.
- `url` (string, required): URL of the page read, after the store's redirects (e.g. /black-friday/).
- `page` (integer, required)
- `tabs` (array, required): The deals pages the store's menu links.
- `deals` (array, required): Products of the page, in page order. Empty when it shows none.
- `has_more` (boolean, required): True when the store links a next page.
- `total` (integer | null, optional): Number of results the page counts.

## FAQ

### What does "List Harman Kardon US deals" do?

List the products on sale in Harman Kardon's US store (www.harmankardon.com): the deals pages its menu links (its Sale page, which points to the current sales event such as Black Friday, and refurbished speakers). Returns the deals pages in tabs (pass one id back as tab; without it the Sale page is read), the total the page counts, and one page of products (pass page for the next) with name, product id, variant id, category, URL, price and price before the discount in USD, the deal label (e.g. "Save 80%"), badges and picture. A deals page with no product returns deals empty. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

### How do I automatically list Harman Kardon US deals on harmankardon.com?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/list_deals

### Is there a harmankardon.com API to list Harman Kardon US deals?

You do not need one. "List Harman Kardon US deals" drives the real harmankardon.com pages in a browser, so it works whether or not harmankardon.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, has_more.

### Do I need to be logged in to harmankardon.com?

No. It only uses pages of harmankardon.com that are reachable without signing in.

### Does it change anything on harmankardon.com, or only read data?

It only reads. It looks things up on harmankardon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/harmankardon.com/list_deals
