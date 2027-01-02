# Search Country Door products

Automatically search Country Door products on countrydoor.com. Search countrydoor.com by keyword or item number, with its sort and page size. Returns one page of results: total, has_next_page and items (id, name, url, price, list_price, price_text, promo, badges such as Sale or New, picture, rating, review_count). price is the first price of a card's range. An empty list means Country Door found nothing for the query. Prices are in US dollars. Country Door shows no delivery place or delivery line on its results: those fields are null.

- Site: countrydoor.com
- Address: `reduck/countrydoor.com/search-products`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/countrydoor.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/countrydoor.com/search-products
```

## Input

- `query` (string, required): Keyword or item number.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: Category - Default sort (Most Popular, the default), z-PriceLowToHigh, z-PriceHighToLow, z-NewestToOldest.
- `page_size` (integer, optional): Results per page, as the site's View menu offers.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)

## FAQ

### What does "Search Country Door products" do?

Search countrydoor.com by keyword or item number, with its sort and page size. Returns one page of results: total, has_next_page and items (id, name, url, price, list_price, price_text, promo, badges such as Sale or New, picture, rating, review_count). price is the first price of a card's range. An empty list means Country Door found nothing for the query. Prices are in US dollars. Country Door shows no delivery place or delivery line on its results: those fields are null.

### How do I automatically search Country Door products on countrydoor.com?

Ask an AI agent connected to Reduck to run reduck/countrydoor.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/countrydoor.com/search-products

### Is there a countrydoor.com API to search Country Door products?

You do not need one. "Search Country Door products" drives the real countrydoor.com pages in a browser, so it works whether or not countrydoor.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, page_size.

### What does it return?

It returns url, page, items, query, total, currency, has_next_page.

### Do I need to be logged in to countrydoor.com?

No. It only uses pages of countrydoor.com that are reachable without signing in.

### Does it change anything on countrydoor.com, or only read data?

It only reads. It looks things up on countrydoor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/countrydoor.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/countrydoor.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/countrydoor.com/search-products
