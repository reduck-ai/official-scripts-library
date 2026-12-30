# Search Bilka products

Automatically search Bilka products on bilka.dk. Search bilka.dk (Denmark) by free text, with the site's own sort orders and filters: price range, brand, category, campaign and stock status. Returns one page of up to 60 products as the result cards show them: product id, name, link, price in Danish kroner, the price before a discount (Før), the member price shown for Salling Group Plus members ("Plus pris 49,-", in coupon), badges such as "Spar 50%" or "Skarp pris", picture, the online and pickup stock lines, energy class and brand, plus the total count, the number of pages and the filter values offered for this search (pass them back in refinements). Wine and other goods sold by the case are priced per case, with the unit price in price_notes. Bilka shows no ratings, and its result cards name no delivery place or exact delivery price; Get Bilka product gives the delivery options for a postcode. A search with no match, or a page past the last one, returns an empty list. Advertised products that the site mixes in have sponsored true.

- Site: bilka.dk
- Address: `reduck/bilka.dk/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bilka.dk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bilka.dk/search-products
```

## Input

- `query` (string, required): Free-text search, for example "hovedtelefoner".
- `page` (integer, optional): Result page, 60 products a page. has_next_page says when to stop.
- `sort` (string, optional): best_match (bedste match, the site's default), price_asc (laveste pris) or price_desc (højeste pris).
- `limit` (integer, optional): The most products to return from the page.
- `price_max` (number, optional): In Danish kroner.
- `price_min` (number, optional): In Danish kroner.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call for the same query, for example "brand:Samsung", "f_category:TV", "f_campaign_name:Tilbud" or "f_stock_availability:På lager online". Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `refinements` (array, required)
- `total_pages` (integer, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)

## FAQ

### What does "Search Bilka products" do?

Search bilka.dk (Denmark) by free text, with the site's own sort orders and filters: price range, brand, category, campaign and stock status. Returns one page of up to 60 products as the result cards show them: product id, name, link, price in Danish kroner, the price before a discount (Før), the member price shown for Salling Group Plus members ("Plus pris 49,-", in coupon), badges such as "Spar 50%" or "Skarp pris", picture, the online and pickup stock lines, energy class and brand, plus the total count, the number of pages and the filter values offered for this search (pass them back in refinements). Wine and other goods sold by the case are priced per case, with the unit price in price_notes. Bilka shows no ratings, and its result cards name no delivery place or exact delivery price; Get Bilka product gives the delivery options for a postcode. A search with no match, or a page past the last one, returns an empty list. Advertised products that the site mixes in have sponsored true.

### How do I automatically search Bilka products on bilka.dk?

Ask an AI agent connected to Reduck to run reduck/bilka.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bilka.dk/search-products

### Is there a bilka.dk API to search Bilka products?

You do not need one. "Search Bilka products" drives the real bilka.dk pages in a browser, so it works whether or not bilka.dk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, refinements, total_pages, has_next_page, total_results.

### Do I need to be logged in to bilka.dk?

No. It only uses pages of bilka.dk that are reachable without signing in.

### Does it change anything on bilka.dk, or only read data?

It only reads. It looks things up on bilka.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bilka.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bilka.dk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bilka.dk/search-products
