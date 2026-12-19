# Search Çiçeksepeti products

Automatically search Çiçeksepeti products on ciceksepeti.com. Search Çiçeksepeti (ciceksepeti.com, Türkiye) by free text, with its sort order, price range and its discounted-only and personalised-only filters. Returns one page of about 30 results in page order: each with its URL, name, price in Turkish lira, the price before a discount and the discount label when the card shows them, picture, rating, review count, delivery line and badge. has_next_page says when to stop. A search with no match returns an empty list and the site's message. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: ciceksepeti.com
- Address: `reduck/ciceksepeti.com/search-products`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ciceksepeti.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ciceksepeti.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "gül".
- `page` (integer, optional): Result page, about 30 results a page.
- `sort` (string, optional): Sort order: 1 recommended (default), 2 price high to low, 3 price low to high, 7 most favourited, 8 most reviewed, 9 newest, 10 best selling.
- `price_max` (number, optional): Maximum price in Turkish lira.
- `price_min` (number, optional): Minimum price in Turkish lira. Give price_max with it.
- `discounted` (boolean, optional): Only products on discount (the site's İndirimli Ürünler filter).
- `personalized` (boolean, optional): Only products that can be personalised (the site's Kişiye Özel filter).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `title` (string | null, optional)
- `message` (string | null, optional): The site's message when nothing matches.

## FAQ

### What does "Search Çiçeksepeti products" do?

Search Çiçeksepeti (ciceksepeti.com, Türkiye) by free text, with its sort order, price range and its discounted-only and personalised-only filters. Returns one page of about 30 results in page order: each with its URL, name, price in Turkish lira, the price before a discount and the discount label when the card shows them, picture, rating, review count, delivery line and badge. has_next_page says when to stop. A search with no match returns an empty list and the site's message. When the site refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Çiçeksepeti products on ciceksepeti.com?

Ask an AI agent connected to Reduck to run reduck/ciceksepeti.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ciceksepeti.com/search-products

### Is there a ciceksepeti.com API to search Çiçeksepeti products?

You do not need one. "Search Çiçeksepeti products" drives the real ciceksepeti.com pages in a browser, so it works whether or not ciceksepeti.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, price_max, price_min, discounted, personalized.

### What does it return?

It returns url, page, items, query, title, message, currency, has_next_page.

### Do I need to be logged in to ciceksepeti.com?

No. It only uses pages of ciceksepeti.com that are reachable without signing in.

### Does it change anything on ciceksepeti.com, or only read data?

It only reads. It looks things up on ciceksepeti.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ciceksepeti.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ciceksepeti.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ciceksepeti.com/search-products
