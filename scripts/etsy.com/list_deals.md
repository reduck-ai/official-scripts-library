# List Etsy deals

Automatically list Etsy deals on etsy.com. List the Etsy (etsy.com) listings on sale in one category, with Etsy's On sale filter, one page (about 64 listings) at a time: each listing's id (the productId get-product takes), name, link, sale price, price before the discount, discount label (for example 50% off), currency, picture, shop, rating, review count, and free shipping when the card shows it. tab picks the category by its id from tabs (home-and-living by default; jewelry, clothing...), page goes further; has_next_page says when to stop. Returns Etsy's count of matching listings and the categories as tabs. A category Etsy does not have fails with cause not_found. When Etsy refuses this browser, the run fails with cause blocked: run it again on another browser. On a managed browser, set the country to US.

- Site: etsy.com
- Address: `reduck/etsy.com/list_deals`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/etsy.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/etsy.com/list_deals
```

## Input

- `tab` (string, optional): The category to read, by its id from tabs (for example jewelry, or a subcategory path such as jewelry/necklaces). Default: home-and-living.
- `page` (integer, optional): Result page, 1-based. has_next_page says when to stop.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional): Etsy's count of listings on sale in this category.
- `currency` (string | null, optional)

## FAQ

### What does "List Etsy deals" do?

List the Etsy (etsy.com) listings on sale in one category, with Etsy's On sale filter, one page (about 64 listings) at a time: each listing's id (the productId get-product takes), name, link, sale price, price before the discount, discount label (for example 50% off), currency, picture, shop, rating, review count, and free shipping when the card shows it. tab picks the category by its id from tabs (home-and-living by default; jewelry, clothing...), page goes further; has_next_page says when to stop. Returns Etsy's count of matching listings and the categories as tabs. A category Etsy does not have fails with cause not_found. When Etsy refuses this browser, the run fails with cause blocked: run it again on another browser. On a managed browser, set the country to US.

### How do I automatically list Etsy deals on etsy.com?

Ask an AI agent connected to Reduck to run reduck/etsy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etsy.com/list_deals

### Is there a etsy.com API to list Etsy deals?

You do not need one. "List Etsy deals" drives the real etsy.com pages in a browser, so it works whether or not etsy.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, total, currency, has_next_page.

### Do I need to be logged in to etsy.com?

No. It only uses pages of etsy.com that are reachable without signing in.

### Does it change anything on etsy.com, or only read data?

It only reads. It looks things up on etsy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/etsy.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etsy.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/etsy.com/list_deals
