# List Alltricks deals

Automatically list Alltricks deals on alltricks.fr. List the products of a deals page of Alltricks (alltricks.fr, French shop and marketplace for cycling, running and outdoor, prices in euros), 48 at a time, in the site's order. The default is Bons Plans, the shop's permanent deals page. tabs lists the deals pages the open page links to (for example bikes, running, outdoor, accessories, then their own subdivisions), and tab reads one of them by its id. Each deal has its id and link (Get Alltricks product takes the link), name, brand, picture, price, the crossed-out price, the manufacturer's recommended price ("Prix conseillé") in a field of its own, discount, the promo code flag in coupon, badges such as "Bon plan", rating, review count, seller, condition for refurbished items, delivery line, and its sizes with their own price and stock. On this page Alltricks compares most prices with the recommended price and crosses nothing out: list_price is then null, and recommended_price holds the price before the discount. Optional: the site's sort orders, its filters (discount band, brand, product type, size and more) by the ids that filters returns, and a price range. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist or is not a deals page is refused with an error that says so. Texts are in French.

- Site: alltricks.fr
- Address: `reduck/alltricks.fr/list_deals`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alltricks.fr/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alltricks.fr/list_deals
```

## Input

- `tab` (string, optional): A deals page, by its id from tabs. Omit for Bons Plans, the shop's main deals page.
- `sort` (string, optional): Sort order of the site.
- `cursor` (integer, optional): next_cursor of the previous page; 1 for the first.
- `filters` (array, optional): Filters as the ids of values in filters of an earlier call with the same tab, for example "Décote %:Plus de 50%" or "Marque:Fox". Values of one group are alternatives; different groups all apply. One the page does not offer is refused.
- `price_max` (number, optional): Maximum price, in euros.
- `price_min` (number, optional): Minimum price, in euros.

## Output

- `tab` (string, required)
- `url` (string, required)
- `tabs` (array, required)
- `deals` (array, required)
- `total` (integer | null, required): The number of articles the page states.
- `filters` (array, required)
- `next_cursor` (integer | null, required)
- `title` (string | null, optional)

## FAQ

### What does "List Alltricks deals" do?

List the products of a deals page of Alltricks (alltricks.fr, French shop and marketplace for cycling, running and outdoor, prices in euros), 48 at a time, in the site's order. The default is Bons Plans, the shop's permanent deals page. tabs lists the deals pages the open page links to (for example bikes, running, outdoor, accessories, then their own subdivisions), and tab reads one of them by its id. Each deal has its id and link (Get Alltricks product takes the link), name, brand, picture, price, the crossed-out price, the manufacturer's recommended price ("Prix conseillé") in a field of its own, discount, the promo code flag in coupon, badges such as "Bon plan", rating, review count, seller, condition for refurbished items, delivery line, and its sizes with their own price and stock. On this page Alltricks compares most prices with the recommended price and crosses nothing out: list_price is then null, and recommended_price holds the price before the discount. Optional: the site's sort orders, its filters (discount band, brand, product type, size and more) by the ids that filters returns, and a price range. Pass next_cursor back as cursor for the next page; it is null on the last page, and a cursor past the last page returns an empty list. A tab that does not exist or is not a deals page is refused with an error that says so. Texts are in French.

### How do I automatically list Alltricks deals on alltricks.fr?

Ask an AI agent connected to Reduck to run reduck/alltricks.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alltricks.fr/list_deals

### Is there a alltricks.fr API to list Alltricks deals?

You do not need one. "List Alltricks deals" drives the real alltricks.fr pages in a browser, so it works whether or not alltricks.fr offers an API for this.

### What information do I need to provide?

Optional: tab, sort, cursor, filters, price_max, price_min.

### What does it return?

It returns tab, url, tabs, deals, title, total, filters, next_cursor.

### Do I need to be logged in to alltricks.fr?

No. It only uses pages of alltricks.fr that are reachable without signing in.

### Does it change anything on alltricks.fr, or only read data?

It only reads. It looks things up on alltricks.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alltricks.fr/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alltricks.fr/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alltricks.fr/list_deals
