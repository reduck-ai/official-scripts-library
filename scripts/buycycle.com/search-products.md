# Search buycycle products

Automatically search buycycle products on buycycle.com. Search buycycle.com, the marketplace of used and new bikes, cycling parts, running and winter sports gear, by free text, with the site's own filters and sorts. Returns one page of up to 52 results with the total, and for each: id, slug, url, name, brand, price, list_price, pictures, condition, its main attributes (size, year, groupset) and badges. price is what the site shows on the card: it includes the buyer protection that comes with every purchase; item_price is the seller's price without it. list_price is the struck-through recommended retail price (PCP, UVP, RRP). Delivery is not in price: Get buycycle product gives it. The site can narrow a search to the category it fits best, such as road bikes; category says which. refinements lists the filters of this search with their values, to pass back as group:value. An empty items list means that nothing matches. country sets the country to deliver to, as the site's settings do (Italy by default), and ships_to names it.

- Site: buycycle.com
- Address: `reduck/buycycle.com/search-products`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/buycycle.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/buycycle.com/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "canyon aeroad".
- `page` (integer, optional): Result page, of up to 52 products. has_next_page says when to stop.
- `sort` (string, optional): Sort order: relevance (best match), new (most recent), highest-price, lowest-price.
- `limit` (integer, optional): Maximum number of products to return from the page.
- `country` (string, optional): Code of the country to deliver to (IT, DE, FR, NL, US), from the countries of the site's settings.
- `language` (string, optional): Language of the store, among those the site offers for the country (it, de, fr, es, en). Default: Italian for Italy, English for another country.
- `price_max` (integer, optional): Maximum seller's price (item_price, without the buyer protection), in the currency of the store.
- `price_min` (integer, optional): Minimum seller's price (item_price, without the buyer protection), in the currency of the store.
- `refinements` (array, optional): The site's filters, each as group:value from refinements of an earlier call, for example "brands:canyon", "frame-sizes:m", "conditions:4", "min-year:2022". Values of one group are alternatives; different groups all apply.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `page` (integer, optional)
- `total` (integer, optional): The number of results the site counts.
- `category` (array, optional): The category the site searched in, from the widest to the narrowest. Its first entry alone means that it searched them all.
- `last_page` (integer, optional)
- `refinements` (array, optional)
- `has_next_page` (boolean, optional)

## FAQ

### What does "Search buycycle products" do?

Search buycycle.com, the marketplace of used and new bikes, cycling parts, running and winter sports gear, by free text, with the site's own filters and sorts. Returns one page of up to 52 results with the total, and for each: id, slug, url, name, brand, price, list_price, pictures, condition, its main attributes (size, year, groupset) and badges. price is what the site shows on the card: it includes the buyer protection that comes with every purchase; item_price is the seller's price without it. list_price is the struck-through recommended retail price (PCP, UVP, RRP). Delivery is not in price: Get buycycle product gives it. The site can narrow a search to the category it fits best, such as road bikes; category says which. refinements lists the filters of this search with their values, to pass back as group:value. An empty items list means that nothing matches. country sets the country to deliver to, as the site's settings do (Italy by default), and ships_to names it.

### How do I automatically search buycycle products on buycycle.com?

Ask an AI agent connected to Reduck to run reduck/buycycle.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buycycle.com/search-products

### Is there a buycycle.com API to search buycycle products?

You do not need one. "Search buycycle products" drives the real buycycle.com pages in a browser, so it works whether or not buycycle.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, language, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, total, category, last_page, refinements, has_next_page.

### Do I need to be logged in to buycycle.com?

No. It only uses pages of buycycle.com that are reachable without signing in.

### Does it change anything on buycycle.com, or only read data?

It only reads. It looks things up on buycycle.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/buycycle.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/buycycle.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/buycycle.com/search-products
