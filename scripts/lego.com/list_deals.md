# List LEGO.com deals

Automatically list LEGO.com deals on lego.com. List the products of the LEGO® Sale page of the official LEGO.com US shop, one page at a time (about 17 to 24 products a page), with its sort orders. Each deal has product code, name, theme, url, price, the struck-through price and the sale percentage ("30% OFF"), images, availability text, rating out of 5 as the card shows it, badges, age range, piece count and Insiders points. Returns the page title, total, has_next_page, the sort options, and tabs: the other sale and offer pages the site links to, whose id can be passed back as tab. A card shows no review count and no delivery line, so review_count, shipping_price and delivery are null: Get LEGO.com product gives them. When the sale has no product, deals is empty. When LEGO.com refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: lego.com
- Address: `reduck/lego.com/list_deals`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lego.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lego.com/list_deals
```

## Input

- `tab` (string, optional): The deals page, by its id from tabs. Default: sales-and-deals (LEGO® Sale).
- `page` (integer, optional): Page of the listing. has_next_page says when to stop.
- `sort` (string, optional): Sort order: FEATURED_DESC (the page's default), AVAILABILITY_DATE_DESC (Newest), PRICE_ASC, PRICE_DESC, PIECE_COUNT_DESC, RATING_DESC, NAME_ASC (A-Z).

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `page` (integer, optional)
- `title` (string | null, optional)
- `total` (integer | null, optional)
- `currency` (string | null, optional)
- `sort_options` (array, optional)

## FAQ

### What does "List LEGO.com deals" do?

List the products of the LEGO® Sale page of the official LEGO.com US shop, one page at a time (about 17 to 24 products a page), with its sort orders. Each deal has product code, name, theme, url, price, the struck-through price and the sale percentage ("30% OFF"), images, availability text, rating out of 5 as the card shows it, badges, age range, piece count and Insiders points. Returns the page title, total, has_next_page, the sort options, and tabs: the other sale and offer pages the site links to, whose id can be passed back as tab. A card shows no review count and no delivery line, so review_count, shipping_price and delivery are null: Get LEGO.com product gives them. When the sale has no product, deals is empty. When LEGO.com refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list LEGO.com deals on lego.com?

Ask an AI agent connected to Reduck to run reduck/lego.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lego.com/list_deals

### Is there a lego.com API to list LEGO.com deals?

You do not need one. "List LEGO.com deals" drives the real lego.com pages in a browser, so it works whether or not lego.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, title, total, currency, sort_options, has_next_page.

### Do I need to be logged in to lego.com?

No. It only uses pages of lego.com that are reachable without signing in.

### Does it change anything on lego.com, or only read data?

It only reads. It looks things up on lego.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lego.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lego.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lego.com/list_deals
