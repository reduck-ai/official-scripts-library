# List Marks & Spencer sale deals

Automatically list Marks & Spencer sale deals on marksandspencer.com. List the reduced products of the sale of Marks & Spencer's UK store (marksandspencer.com), one page of 48 at a time: each product's code, URL, name, brand, sale price and price before the reduction in pounds, badge (for example "30% off"), picture, rating, review count and colours. Returns the sale's sections in tabs (for example womens, mens, kids, sportswear); pass one id as tab to read that section, else the first one is read. When the sale has no section or no product, deals is empty. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: marksandspencer.com
- Address: `reduck/marksandspencer.com/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/marksandspencer.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/marksandspencer.com/list_deals
```

## Input

- `tab` (string, optional): A section of the sale, by its id from tabs (e.g. womens, mens, kids). Omit for the first section.
- `page` (integer, optional): Page of 48 products. has_next_page says when to stop.
- `sort` (string, optional): Sort order: default (relevance), daysSinceLaunch desc (new arrivals), best_seller desc, minPrice asc, maxPrice desc, averageRating desc.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `total` (integer | null, optional)

## FAQ

### What does "List Marks & Spencer sale deals" do?

List the reduced products of the sale of Marks & Spencer's UK store (marksandspencer.com), one page of 48 at a time: each product's code, URL, name, brand, sale price and price before the reduction in pounds, badge (for example "30% off"), picture, rating, review count and colours. Returns the sale's sections in tabs (for example womens, mens, kids, sportswear); pass one id as tab to read that section, else the first one is read. When the sale has no section or no product, deals is empty. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Marks & Spencer sale deals on marksandspencer.com?

Ask an AI agent connected to Reduck to run reduck/marksandspencer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marksandspencer.com/list_deals

### Is there a marksandspencer.com API to list Marks & Spencer sale deals?

You do not need one. "List Marks & Spencer sale deals" drives the real marksandspencer.com pages in a browser, so it works whether or not marksandspencer.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, total, has_next_page.

### Do I need to be logged in to marksandspencer.com?

No. It only uses pages of marksandspencer.com that are reachable without signing in.

### Does it change anything on marksandspencer.com, or only read data?

It only reads. It looks things up on marksandspencer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/marksandspencer.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marksandspencer.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/marksandspencer.com/list_deals
