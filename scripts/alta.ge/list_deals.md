# List Alta deals

Automatically list Alta deals on alta.ge. List the deals of alta.ge (Alta, an electronics shop in Georgia), 16 a page: the products of its discounts page, or of another of its promotions (gifts, new products, online only) by the id from tabs. Optional: the site's sort, a price range, and categories and brands as group:id taken from refinements. Returns url, tab, tab_name, tabs, page, has_next_page, deals and refinements with the number of products of each. Each deal has id, url, name, sku (the shop's code), category, price in GEL, list_price (the struck price before the discount; null for a product that a promotion lists without one), discount_percent, monthly_installment, images, badges, gifts, and only_in_store, true when the item is not sold online. A card shows no brand, stock or delivery line, rating or coupon: those fields are null, and Get Alta product gives the brand and the stock line. An empty deals list means the promotion has no product for these filters, or a page past the last one.

- Site: alta.ge
- Address: `reduck/alta.ge/list_deals`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alta.ge/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alta.ge/list_deals
```

## Input

- `tab` (string, optional): A promotion of the shop, by its id from tabs. Omit for the discounts page.
- `page` (integer, optional): Page of the promotion, 16 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: price_up (cheapest first), price_down (dearest first), az, za (by name) or last_added (newest first). Omit for the site's default order.
- `maxPrice` (number, optional): Maximum price, in GEL.
- `minPrice` (number, optional): Minimum price, in GEL.
- `refinements` (array, optional): Filters as group:id, taken from refinements of an earlier call: category:1, brand:172. Values of one group are combined as the site does.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `tab_name` (string | null, optional)
- `refinements` (array, optional)

## FAQ

### What does "List Alta deals" do?

List the deals of alta.ge (Alta, an electronics shop in Georgia), 16 a page: the products of its discounts page, or of another of its promotions (gifts, new products, online only) by the id from tabs. Optional: the site's sort, a price range, and categories and brands as group:id taken from refinements. Returns url, tab, tab_name, tabs, page, has_next_page, deals and refinements with the number of products of each. Each deal has id, url, name, sku (the shop's code), category, price in GEL, list_price (the struck price before the discount; null for a product that a promotion lists without one), discount_percent, monthly_installment, images, badges, gifts, and only_in_store, true when the item is not sold online. A card shows no brand, stock or delivery line, rating or coupon: those fields are null, and Get Alta product gives the brand and the stock line. An empty deals list means the promotion has no product for these filters, or a page past the last one.

### How do I automatically list Alta deals on alta.ge?

Ask an AI agent connected to Reduck to run reduck/alta.ge/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alta.ge/list_deals

### Is there a alta.ge API to list Alta deals?

You do not need one. "List Alta deals" drives the real alta.ge pages in a browser, so it works whether or not alta.ge offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort, maxPrice, minPrice, refinements.

### What does it return?

It returns tab, url, page, tabs, deals, tab_name, refinements, has_next_page.

### Do I need to be logged in to alta.ge?

No. It only uses pages of alta.ge that are reachable without signing in.

### Does it change anything on alta.ge, or only read data?

It only reads. It looks things up on alta.ge and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alta.ge/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alta.ge/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alta.ge/list_deals
