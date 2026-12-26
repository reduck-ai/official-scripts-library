# Search GOAT products

Automatically search GOAT products on goat.com. Searches GOAT (goat.com) by free text, with the site's sort (popular, newest, oldest, price low to high, high to low) and its filters: brands, colors, genders, conditions (new, new with defects, used), sizes, Sale, Instant and Available Now. Returns one page of 36 results in the site's order. Each result has its name, the page its card links to (the url get-product takes), its slug, its picture, its release date, the price the card shows and the product's retail price. Give country (for example NL) for the prices of the country to ship to; ships_to names the country the prices are for. GOAT takes no postcode. A country it does not ship to gives an error. Also returns the total, next_page (null after the last page) and the values each filter offers, with their counts. The price is the lowest ask of a seller over all sizes, so without a size filter it is often the ask for a small women's or kids' size. Give sizes (for example US_sneakers_men_11.5) to get the price in the size the shopper wears. GOAT shows no rating, review, stock line or delivery price on its cards, so these fields are null. GOAT's search matches words loosely, so other models can be in the results. Prices are asks of sellers and change often.

- Site: goat.com
- Address: `reduck/goat.com/search-products`
- Updated: 2026-12-25 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/goat.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/goat.com/search-products
```

## Input

- `sale` (boolean, required): Only the products the site's Sale filter keeps.
- `sort` (string, required): The site's sort: popular (its default), newest_oldest, oldest_newest, price_low_high or price_high_low. GOAT's price sorts follow its own order, which is not always the order of the prices the cards show.
- `query` (string, required): Free-text search, as typed in GOAT's search box, e.g. "jordan 4" or "Adidas Stan Smith".
- `brands` (array, required): Brand names as filters.brands gives them (its value), e.g. "adidas". Several are alternatives.
- `colors` (array, required): Colors as filters.colors gives them (its value), e.g. "black". Several are alternatives.
- `genders` (array, required): men, women, youth or infant. Several are alternatives.
- `instant` (boolean, required): Only the products the site's Instant filter keeps (ship at once from GOAT).
- `in_stock` (boolean, required): Only the products with a size for sale (the site's Available Now filter).
- `conditions` (array, required): new_no_defects, new_with_defects or used. Several are alternatives. The price of each result is then the lowest ask in these conditions.
- `page` (integer, optional): The page of 36 results: next_page of the previous call.
- `sizes` (array, optional): The site's Size filter, in its own form: US_sneakers_<men|women|youth|infant>_<US size> for shoes (e.g. "US_sneakers_men_11.5", "US_sneakers_women_8"), US_tops_men_<S|M|L|XL|XXL> for tops. Several are alternatives. The price of each result is then the lowest ask in these sizes. Without it, the price is the lowest ask in any size.
- `country` (string, optional): The country to ship to, as an ISO 3166-1 alpha-2 code (e.g. "NL"), as set in GOAT's location picker: it changes the prices. Without it, GOAT takes the country the browser is in. A country GOAT does not ship to gives an error.

## Output

- `url` (string, required): The search page with the query, the filters and the sort, as GOAT writes it.
- `page` (integer, required)
- `items` (array, required): The results in the site's order. GOAT's search matches words loosely: other models of the brand can come between the products of the query.
- `query` (string, required)
- `total` (integer | null, required): The number of results the site gives, all pages together (it stops counting at 10000).
- `filters` (object, required): The values the search page offers in its filters for this search, with the count of results of each: pass a value back in brands, colors, genders or conditions.
- `next_page` (integer | null, required): Pass it back as page; null after the last page.

## FAQ

### What does "Search GOAT products" do?

Searches GOAT (goat.com) by free text, with the site's sort (popular, newest, oldest, price low to high, high to low) and its filters: brands, colors, genders, conditions (new, new with defects, used), sizes, Sale, Instant and Available Now. Returns one page of 36 results in the site's order. Each result has its name, the page its card links to (the url get-product takes), its slug, its picture, its release date, the price the card shows and the product's retail price. Give country (for example NL) for the prices of the country to ship to; ships_to names the country the prices are for. GOAT takes no postcode. A country it does not ship to gives an error. Also returns the total, next_page (null after the last page) and the values each filter offers, with their counts. The price is the lowest ask of a seller over all sizes, so without a size filter it is often the ask for a small women's or kids' size. Give sizes (for example US_sneakers_men_11.5) to get the price in the size the shopper wears. GOAT shows no rating, review, stock line or delivery price on its cards, so these fields are null. GOAT's search matches words loosely, so other models can be in the results. Prices are asks of sellers and change often.

### How do I automatically search GOAT products on goat.com?

Ask an AI agent connected to Reduck to run reduck/goat.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goat.com/search-products

### Is there a goat.com API to search GOAT products?

You do not need one. "Search GOAT products" drives the real goat.com pages in a browser, so it works whether or not goat.com offers an API for this.

### What information do I need to provide?

Required: query, sort, brands, colors, genders, conditions, sale, instant, in_stock. Optional: page, sizes, country.

### What does it return?

It returns url, page, items, query, total, filters, next_page.

### Do I need to be logged in to goat.com?

No. It only uses pages of goat.com that are reachable without signing in.

### Does it change anything on goat.com, or only read data?

It only reads. It looks things up on goat.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/goat.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goat.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/goat.com/search-products
