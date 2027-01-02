# List Costco deals

Automatically list Costco deals on costco.com. List the products of Costco.com's savings pages, one page of 24 at a time: the Savings page of its menu by default, or While Supplies Last or Online-Only by the id from tabs. Each deal gives what its card shows: product id, name, link, price in US dollars, the saving line (for example "After $5.60 OFF"), list_price (the price before that saving), coupon (a further saving that asks something of the shopper, for example "Spend & Save"), picture, rating, review count, the Delivery line and the Buy in Warehouse line, its badges, and whether the card is sponsored. A product of these pages can have no saving: its promo and list_price are then null. A card that asks to sign in or to add to cart for its price has no price. Returns tabs (the savings pages, with the name the menu gives each), total_results, has_next_page and delivery_zip, the ZIP code Costco used for prices and stock. Costco's cards show no item condition and no delivery price, so condition, shipping_price and delivery are null. When Costco refuses the browser, the run fails with cause "blocked".

- Site: costco.com
- Address: `reduck/costco.com/list_deals`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.com/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.com/list_deals
```

## Input

- `tab` (string, optional): The savings page to read, by its id from tabs: OFF (Savings, the default), whilesupplieslast (While Supplies Last), online only (Online-Only).
- `page` (integer, optional): Result page, 24 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as a value of the page's Sort By list: score+desc (Best Match, the default), item_location_pricing_salePrice+desc (Price High to Low), item_location_pricing_salePrice+asc (Price Low to High), item_ratings+desc (Ratings High to Low), item_startDate+desc (Newest).

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required): Costco's savings pages. Pass an id back as tab.
- `deals` (array, required): The cards of the page, in page order, with the sponsored cards the page has drawn when the products are read.
- `currency` (string, required): The currency of every price in this result: USD.
- `has_next_page` (boolean, required)
- `delivery_zip` (string | null, optional): The ZIP code Costco used for prices and stock. Costco sets it from where the browser is.
- `total_results` (integer | null, optional)

## FAQ

### What does "List Costco deals" do?

List the products of Costco.com's savings pages, one page of 24 at a time: the Savings page of its menu by default, or While Supplies Last or Online-Only by the id from tabs. Each deal gives what its card shows: product id, name, link, price in US dollars, the saving line (for example "After $5.60 OFF"), list_price (the price before that saving), coupon (a further saving that asks something of the shopper, for example "Spend & Save"), picture, rating, review count, the Delivery line and the Buy in Warehouse line, its badges, and whether the card is sponsored. A product of these pages can have no saving: its promo and list_price are then null. A card that asks to sign in or to add to cart for its price has no price. Returns tabs (the savings pages, with the name the menu gives each), total_results, has_next_page and delivery_zip, the ZIP code Costco used for prices and stock. Costco's cards show no item condition and no delivery price, so condition, shipping_price and delivery are null. When Costco refuses the browser, the run fails with cause "blocked".

### How do I automatically list Costco deals on costco.com?

Ask an AI agent connected to Reduck to run reduck/costco.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com/list_deals

### Is there a costco.com API to list Costco deals?

You do not need one. "List Costco deals" drives the real costco.com pages in a browser, so it works whether or not costco.com offers an API for this.

### What information do I need to provide?

Optional: tab, page, sort.

### What does it return?

It returns tab, url, page, tabs, deals, currency, delivery_zip, has_next_page, total_results.

### Do I need to be logged in to costco.com?

No. It only uses pages of costco.com that are reachable without signing in.

### Does it change anything on costco.com, or only read data?

It only reads. It looks things up on costco.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.com/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.com/list_deals
