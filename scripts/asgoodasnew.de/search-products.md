# Search asgoodasnew.de products

Automatically search asgoodasnew.de products on asgoodasnew.de. Search asgoodasnew.de, the German shop of refurbished phones, tablets, Macs and electronics, by free-text query. Returns one page of results (12 a page): total_results, has_next_page, currency and items. Each item is one product as its card shows it, with the offer the card lists first in stock (its condition, the price without the site-wide voucher, and the voucher in coupon), and every condition the card lists in variants, each with its own link, price and stock. A product with no condition in stock has price null and availability "Jetzt vormerken!". The card shows no delivery line: delivery and shipping_price are null, and get-product gives them. A search with no match returns an empty list. The shop delivers in Germany only and has no place picker.

- Site: asgoodasnew.de
- Address: `reduck/asgoodasnew.de/search-products`
- Updated: 2027-01-02 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/asgoodasnew.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/asgoodasnew.de/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "iphone 13".
- `page` (integer, optional): Result page, 12 results a page. has_next_page says when to stop.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required): EUR: every price of this result is in euros.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count in the page's headline ("23 Treffer").

## FAQ

### What does "Search asgoodasnew.de products" do?

Search asgoodasnew.de, the German shop of refurbished phones, tablets, Macs and electronics, by free-text query. Returns one page of results (12 a page): total_results, has_next_page, currency and items. Each item is one product as its card shows it, with the offer the card lists first in stock (its condition, the price without the site-wide voucher, and the voucher in coupon), and every condition the card lists in variants, each with its own link, price and stock. A product with no condition in stock has price null and availability "Jetzt vormerken!". The card shows no delivery line: delivery and shipping_price are null, and get-product gives them. A search with no match returns an empty list. The shop delivers in Germany only and has no place picker.

### How do I automatically search asgoodasnew.de products on asgoodasnew.de?

Ask an AI agent connected to Reduck to run reduck/asgoodasnew.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asgoodasnew.de/search-products

### Is there a asgoodasnew.de API to search asgoodasnew.de products?

You do not need one. "Search asgoodasnew.de products" drives the real asgoodasnew.de pages in a browser, so it works whether or not asgoodasnew.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to asgoodasnew.de?

No. It only uses pages of asgoodasnew.de that are reachable without signing in.

### Does it change anything on asgoodasnew.de, or only read data?

It only reads. It looks things up on asgoodasnew.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/asgoodasnew.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/asgoodasnew.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/asgoodasnew.de/search-products
