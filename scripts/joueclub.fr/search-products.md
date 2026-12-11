# Search JouéClub products

Automatically search JouéClub products on joueclub.fr. Searches the JouéClub (joueclub.fr) toy shop, one page of up to 30 products at a time, with the sort and the filters of the site: hero, brand, age, category and customer rating (values from filters of an earlier call), a price range and the filter of products available for delivery. For each product: link, product id (the EAN of its link), JouéClub reference, title, brand, picture, price in EUR, price before a discount with the discount badge and the deal label, rating, review count and availability. Returns the total, the page count and the filters with their values and counts. Pass next_cursor back as cursor for the next page; it is null on the last page. The site filters prices without VAT, so a product can show a price up to 20% above price_max.

- Site: joueclub.fr
- Address: `reduck/joueclub.fr/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/joueclub.fr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/search-products
```

## Input

- `query` (string, required): The words to search, as typed in the JouéClub search box.
- `sort` (string, optional): The sort of the site: recommendation_score.desc (Recommandé pour vous), best_sales.desc (best sellers), price.asc, price.desc, dateAdded.desc (newest), title.asc (A to Z). Omit for the default order of the site.
- `cursor` (string, optional): next_cursor of the previous call, for the next page of results (30 places a page). Omit for the first page.
- `filters` (array, optional): Filters of the site, each a value from filters[].values[].value of an earlier call, for example f_101394:19355203 (a brand). Values of one filter are alternatives; different filters all apply.
- `price_max` (number, optional): Highest price in EUR, without VAT (see price_min).
- `price_min` (number, optional): Lowest price in EUR. The site filters on the price without VAT, so a result can show a price with VAT up to 20% above the bound.
- `in_stock_online` (boolean, optional): True keeps only the products the site can deliver (its filter Disponible en livraison).

## Output

- `url` (string, required)
- `page` (integer, required): The page read, from 1.
- `items` (array, required): The products of this page, in the order of the site.
- `query` (string, required)
- `total` (integer, required): The number of products the search finds, all pages.
- `filters` (array, required): The filters the site offers for this search (hero, brand, age, category, customer rating), with their values and product counts. The price filter is price_min and price_max.
- `currency` (string, required): EUR.
- `page_count` (integer, required): 0 when nothing matches.
- `next_cursor` (string | null, required): Pass it back as cursor for the next page. Null on the last page.

## FAQ

### What does "Search JouéClub products" do?

Searches the JouéClub (joueclub.fr) toy shop, one page of up to 30 products at a time, with the sort and the filters of the site: hero, brand, age, category and customer rating (values from filters of an earlier call), a price range and the filter of products available for delivery. For each product: link, product id (the EAN of its link), JouéClub reference, title, brand, picture, price in EUR, price before a discount with the discount badge and the deal label, rating, review count and availability. Returns the total, the page count and the filters with their values and counts. Pass next_cursor back as cursor for the next page; it is null on the last page. The site filters prices without VAT, so a product can show a price up to 20% above price_max.

### How do I automatically search JouéClub products on joueclub.fr?

Ask an AI agent connected to Reduck to run reduck/joueclub.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/search-products

### Is there a joueclub.fr API to search JouéClub products?

You do not need one. "Search JouéClub products" drives the real joueclub.fr pages in a browser, so it works whether or not joueclub.fr offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, cursor, filters, price_max, price_min, in_stock_online.

### What does it return?

It returns url, page, items, query, total, filters, currency, page_count, next_cursor.

### Do I need to be logged in to joueclub.fr?

No. It only uses pages of joueclub.fr that are reachable without signing in.

### Does it change anything on joueclub.fr, or only read data?

It only reads. It looks things up on joueclub.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/joueclub.fr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/joueclub.fr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/joueclub.fr/search-products
