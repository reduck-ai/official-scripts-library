# Search Citizen watches

Automatically search Citizen watches on citizenwatch.com. Search citizenwatch.com, the shop of the watch brand Citizen, by free text or model number, with the site's sort orders and filters. Returns one page of results, up to 48: each watch's id (its model number), name, url, price, list_price (the price struck through), currency, rating, review_count, picture, badges (New, Limited Edition, DISCONTINUED) and the store's delivery line, with total, has_next_page and the filters this search offers. A card does not say if the watch is in stock: availability is null unless it does, and Get Citizen watch gives it. country picks the store: US (the default, in US dollars), CA (Canadian dollars) or MX (Mexican pesos, in Spanish). Citizen's UK store is another site, so GB is refused. The site opens the watch itself for a model number: the result is then that watch alone. In Canada, the site opens a collection for many words (Promaster, titanium): the results are then that collection's, and url says which. No match gives an empty list.

- Site: citizenwatch.com
- Address: `reduck/citizenwatch.com/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/citizenwatch.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/citizenwatch.com/search-products
```

## Input

- `query` (string, required): Free text ("tsuyosa", "titanium dive watch") or a model number ("NJ0150-56E").
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: best-sellers, new-arrivals, low-high (price low to high) or high-low. The site sorts on the price before a discount. Omit for the site's best matches.
- `limit` (integer, optional): Results a page, 48 at most.
- `country` (string, optional): The store to search, which delivers to its own country: US (default), CA or MX, as the site's region picker offers.
- `refinements` (array, optional): Filters as group:value, taken from filters of a first search in the same store, for example c_colorFilter:Black or price:(299..599). Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required): The page the site ended on.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required): The number of products the site counts for this search.
- `country` (string, required): The country of the store searched.
- `filters` (array, required): The filters this search offers. Empty when the site opened one watch or found none in Canada or Mexico.
- `heading` (string | null, required): The title of that page: the search, or the collection or watch the site opened for it.
- `currency` (string, required): The currency of the store.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Citizen watches" do?

Search citizenwatch.com, the shop of the watch brand Citizen, by free text or model number, with the site's sort orders and filters. Returns one page of results, up to 48: each watch's id (its model number), name, url, price, list_price (the price struck through), currency, rating, review_count, picture, badges (New, Limited Edition, DISCONTINUED) and the store's delivery line, with total, has_next_page and the filters this search offers. A card does not say if the watch is in stock: availability is null unless it does, and Get Citizen watch gives it. country picks the store: US (the default, in US dollars), CA (Canadian dollars) or MX (Mexican pesos, in Spanish). Citizen's UK store is another site, so GB is refused. The site opens the watch itself for a model number: the result is then that watch alone. In Canada, the site opens a collection for many words (Promaster, titanium): the results are then that collection's, and url says which. No match gives an empty list.

### How do I automatically search Citizen watches on citizenwatch.com?

Ask an AI agent connected to Reduck to run reduck/citizenwatch.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citizenwatch.com/search-products

### Is there a citizenwatch.com API to search Citizen watches?

You do not need one. "Search Citizen watches" drives the real citizenwatch.com pages in a browser, so it works whether or not citizenwatch.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, refinements.

### What does it return?

It returns url, page, items, query, total, country, filters, heading, currency, has_next_page.

### Do I need to be logged in to citizenwatch.com?

No. It only uses pages of citizenwatch.com that are reachable without signing in.

### Does it change anything on citizenwatch.com, or only read data?

It only reads. It looks things up on citizenwatch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/citizenwatch.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citizenwatch.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/citizenwatch.com/search-products
