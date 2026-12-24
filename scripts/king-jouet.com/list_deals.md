# List King Jouet deals

Automatically list King Jouet deals on king-jouet.com. List the products of King Jouet's Promotions page (king-jouet.com), one page of about 50 at a time, in the site's order: each product's reference, name, link, picture, price and price before the discount in euros, discount (for example 15%), the labels its card shows, rating and vote count, brand, licence, category path, whether the web site sells it, and whether it is a pre-order. Returns the deals pages the site lists in tabs; pass one's id as tab to read it. Also returns the total product and page counts and has_next_page; a page past the last one gives an empty list.

- Site: king-jouet.com
- Address: `reduck/king-jouet.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/king-jouet.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/king-jouet.com/list_deals
```

## Input

- `tab` (string, optional): A deals page of the site, by its id from tabs (for example promotions).
- `page` (integer, optional): Page of the list, 1 for the first.

## Output

- `tab` (string, required)
- `url` (string, required): The deals page read.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `currency` (string, required): The currency of the prices, as a code: EUR.
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "List King Jouet deals" do?

List the products of King Jouet's Promotions page (king-jouet.com), one page of about 50 at a time, in the site's order: each product's reference, name, link, picture, price and price before the discount in euros, discount (for example 15%), the labels its card shows, rating and vote count, brand, licence, category path, whether the web site sells it, and whether it is a pre-order. Returns the deals pages the site lists in tabs; pass one's id as tab to read it. Also returns the total product and page counts and has_next_page; a page past the last one gives an empty list.

### How do I automatically list King Jouet deals on king-jouet.com?

Ask an AI agent connected to Reduck to run reduck/king-jouet.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/king-jouet.com/list_deals

### Is there a king-jouet.com API to list King Jouet deals?

You do not need one. "List King Jouet deals" drives the real king-jouet.com pages in a browser, so it works whether or not king-jouet.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to king-jouet.com?

No. It only uses pages of king-jouet.com that are reachable without signing in.

### Does it change anything on king-jouet.com, or only read data?

It only reads. It looks things up on king-jouet.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/king-jouet.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/king-jouet.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/king-jouet.com/list_deals
