# List Allegro deals

Automatically list Allegro deals on allegro.pl. List the offers of Allegro's deals zone (Strefa Okazji, "wszystkie okazje i promocje") in one category or for a search, one page of results at a time: each deal's product_id, name, url, price, coupon (the text of the coupon the card shows, null when none; price is without it), deposit (the packaging deposit the card adds to the price, null when none), list_price (the struck-through "cena z 30 dni", the lowest price of the 30 days before the cut), discount_label (for example "-8%", or "Tylko w Smart!" when the price is only for members of Allegro Smart!), list_price_label, currency, rating, review_count, images, seller, condition, availability, delivery, shipping_price, promoted and sponsored. Without a category or a query it lists the deals in Smartphones (category 165). Pass tab, an id from tabs, to read one part of the deals zone only (for example Allegro's seasonal offers or Smart! only deals); tabs lists the parts Allegro offers for this view, and change with Allegro's campaigns. Prices are in Polish zloty (PLN), text in Polish. product_id is the offer number that Get Allegro product takes.

- Site: allegro.pl
- Address: `reduck/allegro.pl/list_deals`
- Updated: 2026-12-28 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allegro.pl/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allegro.pl/list_deals
```

## Input

- `tab` (string, optional): A part of the deals zone, by its id from tabs. Default strefa-okazji: all deals and promotions.
- `page` (integer, optional): Result page. last_page says how far Allegro goes.
- `query` (string, optional): Free-text search to keep to its deals, in Polish or English.
- `category_id` (string, optional): Allegro category id (the category_path ids of Get Allegro product, or the number at the end of an allegro.pl/kategoria/ link). Default 165 (Smartphones) when no query is given.

## Output

- `tab` (string, required)
- `url` (string, required)
- `page` (integer, required)
- `tabs` (array, required)
- `deals` (array, required)
- `last_page` (integer | null, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "List Allegro deals" do?

List the offers of Allegro's deals zone (Strefa Okazji, "wszystkie okazje i promocje") in one category or for a search, one page of results at a time: each deal's product_id, name, url, price, coupon (the text of the coupon the card shows, null when none; price is without it), deposit (the packaging deposit the card adds to the price, null when none), list_price (the struck-through "cena z 30 dni", the lowest price of the 30 days before the cut), discount_label (for example "-8%", or "Tylko w Smart!" when the price is only for members of Allegro Smart!), list_price_label, currency, rating, review_count, images, seller, condition, availability, delivery, shipping_price, promoted and sponsored. Without a category or a query it lists the deals in Smartphones (category 165). Pass tab, an id from tabs, to read one part of the deals zone only (for example Allegro's seasonal offers or Smart! only deals); tabs lists the parts Allegro offers for this view, and change with Allegro's campaigns. Prices are in Polish zloty (PLN), text in Polish. product_id is the offer number that Get Allegro product takes.

### How do I automatically list Allegro deals on allegro.pl?

Ask an AI agent connected to Reduck to run reduck/allegro.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.pl/list_deals

### Is there a allegro.pl API to list Allegro deals?

You do not need one. "List Allegro deals" drives the real allegro.pl pages in a browser, so it works whether or not allegro.pl offers an API for this.

### What information do I need to provide?

Optional: tab, page, query, category_id.

### What does it return?

It returns tab, url, page, tabs, deals, last_page, has_next_page, total_results.

### Do I need to be logged in to allegro.pl?

No. It only uses pages of allegro.pl that are reachable without signing in.

### Does it change anything on allegro.pl, or only read data?

It only reads. It looks things up on allegro.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allegro.pl/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.pl/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allegro.pl/list_deals
