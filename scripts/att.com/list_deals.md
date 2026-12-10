# List AT&T accessory deals

Automatically list AT&T accessory deals on att.com. List the products AT&T's online store sells below their regular price, from its accessories deals listing, 24 at a time: each deal's product and SKU id, title, brand, product URL, image, deal price and price before discount in USD, rating and review count. Optional: a deals category (headphones, cases, chargers, screen protectors…) by its id from tabs, and the page. Returns the total count of deals, whether a next page exists, and the deals categories of the listing. An unknown category is refused.

- Site: att.com
- Address: `reduck/att.com/list_deals`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/att.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/att.com/list_deals
```

## Input

- `tab` (string, optional): A deals category, by its id from tabs of an earlier call (for example headphones, cases, chargers, screen-protectors). Omit for all accessory deals.
- `page` (integer, optional): Page of 24 deals, as the listing's Load more button loads them. 1 for the first.

## Output

- `tab` (string, required): The deals category read (all for every accessory deal).
- `url` (string, required): The deals listing read.
- `page` (integer, required): The page returned.
- `tabs` (array, required): Deals categories of the listing; pass an id back as tab.
- `deals` (array, required): Products below their regular price, in the listing's order.
- `has_next_page` (boolean | null, optional): True when a later page has more deals.
- `total_results` (integer | null, optional): Number of deals the listing counts in this category.

## FAQ

### What does "List AT&T accessory deals" do?

List the products AT&T's online store sells below their regular price, from its accessories deals listing, 24 at a time: each deal's product and SKU id, title, brand, product URL, image, deal price and price before discount in USD, rating and review count. Optional: a deals category (headphones, cases, chargers, screen protectors…) by its id from tabs, and the page. Returns the total count of deals, whether a next page exists, and the deals categories of the listing. An unknown category is refused.

### How do I automatically list AT&T accessory deals on att.com?

Ask an AI agent connected to Reduck to run reduck/att.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/list_deals

### Is there a att.com API to list AT&T accessory deals?

You do not need one. "List AT&T accessory deals" drives the real att.com pages in a browser, so it works whether or not att.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, has_next_page, total_results.

### Do I need to be logged in to att.com?

No. It only uses pages of att.com that are reachable without signing in.

### Does it change anything on att.com, or only read data?

It only reads. It looks things up on att.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/att.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/att.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/att.com/list_deals
