# Search Bonito products

Automatically search Bonito products on bonito.pl. Search bonito.pl, a Polish shop for books, toys, games and household goods, by free text or barcode, with the shop's own sort and filters: category, price range, release date, clearance items only, available items only. Returns one page of up to 24 products in page order, each with its id, URL, name, author or brand lines, price in Polish zloty, the earlier or cover price the card shows, picture, stock line and badges, with the total number of results and has_next_page. Unavailable products are left out unless available_only is false. A search with no match, or a page past the last one, returns an empty list. The result cards show no rating, condition or delivery: Get Bonito product gives the rating and delivery of a product.

- Site: bonito.pl
- Address: `reduck/bonito.pl/search-products`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonito.pl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonito.pl/search-products
```

## Input

- `query` (string, required): Free text, or a barcode (EAN, ISBN).
- `page` (integer, optional): Result page, 24 products each. has_next_page says when to stop.
- `sort` (string, optional): The shop's sort orders. date is the release date.
- `category` (integer, optional): One of the shop's categories: 1 books, 2 toys, 3 audiobooks, 4 music, 5 games, 6 puzzles, 7 stationery, 9 films, 10 mother and child, 11 electronics, 12 home and garden, 13 pets, 14 sport and tourism, 15 clothing and accessories, 16 party, 17 coffee and tea, 18 health and beauty.
- `price_max` (number, optional): Highest price, in zloty.
- `price_min` (number, optional): Lowest price, in zloty.
- `sale_only` (boolean, optional): Only the products in the shop's clearance sale.
- `released_to` (string, optional): Latest release date, as YYYY-MM-DD.
- `released_from` (string, optional): Earliest release date, as YYYY-MM-DD.
- `available_only` (boolean, optional): Leave out the products the shop cannot sell now, as the site does by default.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Bonito products" do?

Search bonito.pl, a Polish shop for books, toys, games and household goods, by free text or barcode, with the shop's own sort and filters: category, price range, release date, clearance items only, available items only. Returns one page of up to 24 products in page order, each with its id, URL, name, author or brand lines, price in Polish zloty, the earlier or cover price the card shows, picture, stock line and badges, with the total number of results and has_next_page. Unavailable products are left out unless available_only is false. A search with no match, or a page past the last one, returns an empty list. The result cards show no rating, condition or delivery: Get Bonito product gives the rating and delivery of a product.

### How do I automatically search Bonito products on bonito.pl?

Ask an AI agent connected to Reduck to run reduck/bonito.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonito.pl/search-products

### Is there a bonito.pl API to search Bonito products?

You do not need one. "Search Bonito products" drives the real bonito.pl pages in a browser, so it works whether or not bonito.pl offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, category, price_max, price_min, sale_only, released_to, released_from, available_only.

### What does it return?

It returns url, page, items, query, has_next_page, total_results.

### Do I need to be logged in to bonito.pl?

No. It only uses pages of bonito.pl that are reachable without signing in.

### Does it change anything on bonito.pl, or only read data?

It only reads. It looks things up on bonito.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonito.pl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonito.pl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonito.pl/search-products
