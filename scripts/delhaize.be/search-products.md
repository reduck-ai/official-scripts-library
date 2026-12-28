# Search Delhaize Belgium products

Automatically search Delhaize Belgium products on delhaize.be. Search the Belgian supermarket Delhaize (delhaize.be) by free text, in Dutch or French, one page of 20 products at a time (limit sets up to 50), with the site's sort orders and every filter it offers for the search (category, promotions, own brands, brand, price band, allergens, organic, Nutri-Score). Each product has its id and link (Get Delhaize Belgium product takes both), name, brand, size, price in euros, the struck-through price when it is reduced, unit price, promotions as the site writes them ("2+1 gratis", "-25%") with whether they need the SuperPlus card or an online order, picture and Nutri-Score. zipCode sets the Belgian delivery postcode: stock is then that of the store that delivers there, ships_to names the postcode and delivery gives the first free slot with its cost. Delivery is in Belgium only. An out-of-stock product has no price, as on the site, and availability is the site's line. For some words the site opens a category: its products are returned and redirected_category names it. When nothing holds the words, the site shows about 20 products it finds close to them, and approximate is true. A page past the last one, or filters that nothing meets, return an empty list. Sponsored products are left out.

- Site: delhaize.be
- Address: `reduck/delhaize.be/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/delhaize.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/delhaize.be/search-products
```

## Input

- `query` (string, required): What to search for, in the language chosen.
- `page` (integer, optional): Page of results.
- `sort` (string, optional): Order of the results: relevance, lowest price per item, or best Nutri-Score first.
- `limit` (integer, optional): Results per page. The site shows 20.
- `filters` (array, optional): Filters to apply, each as filters of an earlier search gives it, e.g. offers:true for promotions, ownBrands:true, isBio:true or manufacturerNameFacet:Alpro.
- `zipCode` (string, optional): A Belgian postcode, e.g. 1000: stock and delivery are then those of the store that delivers there.
- `language` (string, optional): Language of the site: Dutch or French.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `total_count` (integer, required)
- `has_next_page` (boolean, required)
- `ships_to` (string | null, optional)
- `approximate` (boolean, optional): True when nothing holds the words searched and the site shows products it finds close to them.
- `redirected_category` (string | null, optional): The id of the category whose page the site opens for this search ("melk"), else null.

## FAQ

### What does "Search Delhaize Belgium products" do?

Search the Belgian supermarket Delhaize (delhaize.be) by free text, in Dutch or French, one page of 20 products at a time (limit sets up to 50), with the site's sort orders and every filter it offers for the search (category, promotions, own brands, brand, price band, allergens, organic, Nutri-Score). Each product has its id and link (Get Delhaize Belgium product takes both), name, brand, size, price in euros, the struck-through price when it is reduced, unit price, promotions as the site writes them ("2+1 gratis", "-25%") with whether they need the SuperPlus card or an online order, picture and Nutri-Score. zipCode sets the Belgian delivery postcode: stock is then that of the store that delivers there, ships_to names the postcode and delivery gives the first free slot with its cost. Delivery is in Belgium only. An out-of-stock product has no price, as on the site, and availability is the site's line. For some words the site opens a category: its products are returned and redirected_category names it. When nothing holds the words, the site shows about 20 products it finds close to them, and approximate is true. A page past the last one, or filters that nothing meets, return an empty list. Sponsored products are left out.

### How do I automatically search Delhaize Belgium products on delhaize.be?

Ask an AI agent connected to Reduck to run reduck/delhaize.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delhaize.be/search-products

### Is there a delhaize.be API to search Delhaize Belgium products?

You do not need one. "Search Delhaize Belgium products" drives the real delhaize.be pages in a browser, so it works whether or not delhaize.be offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, zipCode, language.

### What does it return?

It returns url, page, items, query, filters, currency, ships_to, approximate, total_count, has_next_page, redirected_category.

### Do I need to be logged in to delhaize.be?

No. It only uses pages of delhaize.be that are reachable without signing in.

### Does it change anything on delhaize.be, or only read data?

It only reads. It looks things up on delhaize.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/delhaize.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delhaize.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/delhaize.be/search-products
