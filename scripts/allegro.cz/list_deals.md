# List Allegro.cz deals

Automatically list Allegro.cz deals on allegro.cz. List the offers of Allegro Czechia's deals (the "Akce" filter of allegro.cz listings) in one category or for a search, one page of results at a time: each deal's product_id, name, url, price, list_price (the struck-through "cena za posledních 30 dnů", the lowest price of the 30 days before the cut), discount_label (for example "-8%"), list_price_label, currency, rating, review_count, images, seller, condition, availability, delivery, shipping_price, promoted and sponsored. Without a category or a query it lists the deals in Smartphones (category 165). Pass tab, an id from tabs, to read one kind of deal only (for example Allegro's Christmas offers or its seasonal offers and discounts); tabs lists the kinds Allegro offers for this view, and change with Allegro's campaigns. Prices are in Czech koruna (CZK), text in Czech. product_id is the offer number that Get Allegro.cz product takes. Allegro.cz shows a slider captcha to browsers outside Czechia: run it from Czechia. When Allegro refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: allegro.cz
- Address: `reduck/allegro.cz/list_deals`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/allegro.cz/list_deals`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/allegro.cz/list_deals
```

## Input

- `tab` (string, optional): A kind of deal, by its id from tabs. Default akce: all of Allegro's deals.
- `page` (integer, optional): Result page. last_page says how far Allegro goes.
- `query` (string, optional): Free-text search to keep to its deals, in Czech or English.
- `category_id` (string, optional): Allegro category id (the category_path ids of Get Allegro.cz product, or the number at the end of an allegro.cz/kategorie/ link). Default 165 (Smartphones) when no query is given.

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

### What does "List Allegro.cz deals" do?

List the offers of Allegro Czechia's deals (the "Akce" filter of allegro.cz listings) in one category or for a search, one page of results at a time: each deal's product_id, name, url, price, list_price (the struck-through "cena za posledních 30 dnů", the lowest price of the 30 days before the cut), discount_label (for example "-8%"), list_price_label, currency, rating, review_count, images, seller, condition, availability, delivery, shipping_price, promoted and sponsored. Without a category or a query it lists the deals in Smartphones (category 165). Pass tab, an id from tabs, to read one kind of deal only (for example Allegro's Christmas offers or its seasonal offers and discounts); tabs lists the kinds Allegro offers for this view, and change with Allegro's campaigns. Prices are in Czech koruna (CZK), text in Czech. product_id is the offer number that Get Allegro.cz product takes. Allegro.cz shows a slider captcha to browsers outside Czechia: run it from Czechia. When Allegro refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically list Allegro.cz deals on allegro.cz?

Ask an AI agent connected to Reduck to run reduck/allegro.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.cz/list_deals

### Is there a allegro.cz API to list Allegro.cz deals?

You do not need one. "List Allegro.cz deals" drives the real allegro.cz pages in a browser, so it works whether or not allegro.cz offers an API for this.

### What information do I need to provide?

Optional: tab, page, query, category_id.

### What does it return?

It returns tab, url, page, tabs, deals, last_page, has_next_page, total_results.

### Do I need to be logged in to allegro.cz?

No. It only uses pages of allegro.cz that are reachable without signing in.

### Does it change anything on allegro.cz, or only read data?

It only reads. It looks things up on allegro.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/allegro.cz/list_deals, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/allegro.cz/list_deals

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/allegro.cz/list_deals
