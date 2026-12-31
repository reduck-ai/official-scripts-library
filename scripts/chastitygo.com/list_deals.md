# List ChastityGo deals

Automatically list ChastityGo deals on chastitygo.com. List the reduced products of ChastityGo (chastitygo.com, an adult shop of chastity devices and accessories). The shop has no sale page: this reads one page of its listing (30 products, most popular first) and returns in deals those whose price is shown with a struck-through price before the discount. Each deal has its id and link (Get ChastityGo product takes either), name, SKU, price and price before the discount in US dollars, badges, picture, rating, review count and whether it is in stock. tabs gives the shop's categories: pass an id back as tab to read that one; without tab, the whole shop is read. Pass page to go on, until has_next_page is false: a page can hold no reduced product, and deals is then empty. products_on_page says how many products the page held. store_coupons lists the shop's discount codes with their conditions. A card shows no delivery, so these fields are null.

- Site: chastitygo.com
- Address: `reduck/chastitygo.com/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chastitygo.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chastitygo.com/list_deals
```

## Input

- `tab` (string, optional): A category, by its id from tabs, for example chastity-cages. Default: shop, all the products.
- `page` (integer, optional): Page of the listing, 30 products a page.
- `sort` (string, optional): Sort order of the listing: popularity, rating (average rating), date (latest), price (low to high), price-desc (high to low).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `has_next_page` (boolean, required)
- `products_on_page` (integer, required)
- `currency` (string | null, optional)
- `store_coupons` (array | null, optional): The discount codes of the shop's Coupon Info page, to type at checkout. They are not taken off price. Null when that page did not answer.
- `total_products` (integer | null, optional): The products of the listing, reduced or not.

## FAQ

### What does "List ChastityGo deals" do?

List the reduced products of ChastityGo (chastitygo.com, an adult shop of chastity devices and accessories). The shop has no sale page: this reads one page of its listing (30 products, most popular first) and returns in deals those whose price is shown with a struck-through price before the discount. Each deal has its id and link (Get ChastityGo product takes either), name, SKU, price and price before the discount in US dollars, badges, picture, rating, review count and whether it is in stock. tabs gives the shop's categories: pass an id back as tab to read that one; without tab, the whole shop is read. Pass page to go on, until has_next_page is false: a page can hold no reduced product, and deals is then empty. products_on_page says how many products the page held. store_coupons lists the shop's discount codes with their conditions. A card shows no delivery, so these fields are null.

### How do I automatically list ChastityGo deals on chastitygo.com?

Ask an AI agent connected to Reduck to run reduck/chastitygo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chastitygo.com/list_deals

### Is there a chastitygo.com API to list ChastityGo deals?

You do not need one. "List ChastityGo deals" drives the real chastitygo.com pages in a browser, so it works whether or not chastitygo.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, has_next_page, store_coupons, total_products, products_on_page.

### Do I need to be logged in to chastitygo.com?

No. It only uses pages of chastitygo.com that are reachable without signing in.

### Does it change anything on chastitygo.com, or only read data?

It only reads. It looks things up on chastitygo.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chastitygo.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chastitygo.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chastitygo.com/list_deals
