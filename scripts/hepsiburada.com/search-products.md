# Search Hepsiburada products

Automatically search Hepsiburada products on hepsiburada.com. Search Hepsiburada (hepsiburada.com, Turkey) by free text, with its sort orders, a price range in Turkish lira and a brand filter. Returns one page of up to 36 results in items (product_id for Get Hepsiburada product, name, url, price, list_price, premium_price, currency, rating, review_count, images, labels, seller, sponsored, in_stock, availability, condition, shipping_price, delivery), total_results, page, last_page, has_next_page, the term the site searched for, and the brands the site offers for the search (pass one back as brand). Prices are in Turkish lira; premium_price is the lower price the card shows for Hepsiburada Premium members. Result cards show no stock or delivery line, so availability, delivery and shipping_price are null: Get Hepsiburada product gives them. Hepsiburada caps the stated total at 10000. Text is in Turkish. A search with no match, or a page past the last one, returns an empty list.

- Site: hepsiburada.com
- Address: `reduck/hepsiburada.com/search-products`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hepsiburada.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hepsiburada.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box (for example kulaklik).
- `page` (integer, optional): Results page, from 1 (36 a page).
- `sort` (string, optional): Sort order: the site's recommended order, lowest price, highest price, best sellers, most reviewed, highest rated, highest discount, or newest.
- `brand` (string, optional): Brand, as the value of one of brand_options of a previous result (for example jbl).
- `price_max` (integer, optional): Highest price in Turkish lira.
- `price_min` (integer, optional): Lowest price in Turkish lira.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): TRY: every price is in Turkish lira.
- `brand_options` (array, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): As the site states it (capped at 10000).
- `last_page` (integer | null, optional)
- `searched_query` (string | null, optional): The term the site searched for (it corrects typos).

## FAQ

### What does "Search Hepsiburada products" do?

Search Hepsiburada (hepsiburada.com, Turkey) by free text, with its sort orders, a price range in Turkish lira and a brand filter. Returns one page of up to 36 results in items (product_id for Get Hepsiburada product, name, url, price, list_price, premium_price, currency, rating, review_count, images, labels, seller, sponsored, in_stock, availability, condition, shipping_price, delivery), total_results, page, last_page, has_next_page, the term the site searched for, and the brands the site offers for the search (pass one back as brand). Prices are in Turkish lira; premium_price is the lower price the card shows for Hepsiburada Premium members. Result cards show no stock or delivery line, so availability, delivery and shipping_price are null: Get Hepsiburada product gives them. Hepsiburada caps the stated total at 10000. Text is in Turkish. A search with no match, or a page past the last one, returns an empty list.

### How do I automatically search Hepsiburada products on hepsiburada.com?

Ask an AI agent connected to Reduck to run reduck/hepsiburada.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hepsiburada.com/search-products

### Is there a hepsiburada.com API to search Hepsiburada products?

You do not need one. "Search Hepsiburada products" drives the real hepsiburada.com pages in a browser, so it works whether or not hepsiburada.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, price_max, price_min.

### What does it return?

It returns url, page, items, query, currency, last_page, brand_options, has_next_page, total_results, searched_query.

### Do I need to be logged in to hepsiburada.com?

No. It only uses pages of hepsiburada.com that are reachable without signing in.

### Does it change anything on hepsiburada.com, or only read data?

It only reads. It looks things up on hepsiburada.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hepsiburada.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hepsiburada.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hepsiburada.com/search-products
