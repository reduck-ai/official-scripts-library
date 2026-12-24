# List Kiabi deals

Automatically list Kiabi deals on kiabi.com. List the products of the Kiabi France shop (kiabi.com, prices in euros) by biggest reduction first, 40 a page. Each product gives its product id, link, name, brand, color, price, list price (the same as price when it has no reduction), discount percent, pictures, rating, review count, seller (Kiabi or a partner seller), whether it can be bought online and its sizes, each with the sku to pass to Add Kiabi product to cart. Without tab, it reads the Soldes page, which holds few products and no reduction between two sales. Pass tab promotions for the whole shop by reduction. Returns the tabs, the total and has_next_page: stop paging when it is false. Pass a link to Get Kiabi product for its delivery and stock.

- Site: kiabi.com
- Address: `reduck/kiabi.com/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kiabi.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kiabi.com/list_deals
```

## Input

- `tab` (string, optional): A tab by its id from tabs: soldes (the Soldes page, the default) or promotions (every Kiabi product below its list price, biggest reduction first).
- `page` (integer, optional): Page of 40 products, starting at 1. Stop when has_next_page is false.

## Output

- `tab` (string, required)
- `url` (string | null, required): The deals page read. Null for promotions, which covers the whole catalogue.
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required): The products of the tab, biggest reduction first. A product whose list price equals its price has no reduction.
- `currency` (string | null, required): ISO 4217 code of every price of this page (EUR).
- `total_pages` (integer | null, required): Kiabi shows at most 25 pages.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Kiabi deals" do?

List the products of the Kiabi France shop (kiabi.com, prices in euros) by biggest reduction first, 40 a page. Each product gives its product id, link, name, brand, color, price, list price (the same as price when it has no reduction), discount percent, pictures, rating, review count, seller (Kiabi or a partner seller), whether it can be bought online and its sizes, each with the sku to pass to Add Kiabi product to cart. Without tab, it reads the Soldes page, which holds few products and no reduction between two sales. Pass tab promotions for the whole shop by reduction. Returns the tabs, the total and has_next_page: stop paging when it is false. Pass a link to Get Kiabi product for its delivery and stock.

### How do I automatically list Kiabi deals on kiabi.com?

Ask an AI agent connected to Reduck to run reduck/kiabi.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kiabi.com/list_deals

### Is there a kiabi.com API to list Kiabi deals?

You do not need one. "List Kiabi deals" drives the real kiabi.com pages in a browser, so it works whether or not kiabi.com offers an API for this.

### What information do I need to provide?

Optional: tab, page.

### What does it return?

It returns tab, url, page, tabs, deals, currency, total_pages, has_next_page, total_results.

### Do I need to be logged in to kiabi.com?

No. It only uses pages of kiabi.com that are reachable without signing in.

### Does it change anything on kiabi.com, or only read data?

It only reads. It looks things up on kiabi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kiabi.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kiabi.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kiabi.com/list_deals
