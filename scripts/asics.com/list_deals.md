# List ASICS Singapore deals

Automatically list ASICS Singapore deals on asics.com. List the reduced products of the ASICS Singapore store (asics.com/sg), from its Sale pages, 24 a page, in the page's order. Each deal has its style code (id, which get-product takes), URL, name, the line under it, price and price before the discount in Singapore dollars, picture, badges, rating and review count. tabs are the store's Sale pages (all sale, men, women, kids, sportstyle, 20%/30%/40% off and up), each with an id to pass back as tab; without tab, the whole Sale page is read. total is the product count the page shows, and has_next_page says whether more pages follow. deals is empty when the page says it holds no product.

- Site: asics.com
- Address: `reduck/asics.com/list_deals`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asics.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asics.com/list_deals
```

## Input

- `tab` (string, optional): The id of a Sale page, from tabs, for example mens-sale or sale-30-off-above. Default: sale, the whole Sale page.
- `page` (integer, optional): Result page, 24 products a page.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)
- `currency` (string | null, optional)

## FAQ

### What does "List ASICS Singapore deals" do?

List the reduced products of the ASICS Singapore store (asics.com/sg), from its Sale pages, 24 a page, in the page's order. Each deal has its style code (id, which get-product takes), URL, name, the line under it, price and price before the discount in Singapore dollars, picture, badges, rating and review count. tabs are the store's Sale pages (all sale, men, women, kids, sportstyle, 20%/30%/40% off and up), each with an id to pass back as tab; without tab, the whole Sale page is read. total is the product count the page shows, and has_next_page says whether more pages follow. deals is empty when the page says it holds no product.

### How do I automatically list ASICS Singapore deals on asics.com?

Ask an AI agent connected to Reduck to run reduck/asics.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asics.com/list_deals

### Is there a asics.com API to list ASICS Singapore deals?

You do not need one. "List ASICS Singapore deals" drives the real asics.com pages in a browser, so it works whether or not asics.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to asics.com?

No. It only uses pages of asics.com that are reachable without signing in.

### Does it change anything on asics.com, or only read data?

It only reads. It looks things up on asics.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asics.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asics.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asics.com/list_deals
