# Search Cettire products

Automatically search Cettire products on cettire.com. Search Cettire, the luxury fashion store, by free text, with its filters: department (women, men, kids), designers, sizes, colours and sale items only. Returns one page of results (48 a page) in Cettire's relevance order: total, has_next_page, currency and items (id, url, name, brand, price, list_price struck through when reduced, currency, images, category, final_sale, ships_to). Prices are those of the shipping country chosen in Cettire's location picker (country, India by default), duties included as the site states, in the currency the site uses for that country (US dollars for India). An empty list means Cettire found no product for the query.

- Site: cettire.com
- Address: `reduck/cettire.com/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cettire.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cettire.com/search-products
```

## Input

- `query` (string, required): Free-text search, e.g. "gucci belt".
- `page` (integer, optional): Result page, 48 results a page.
- `sizes` (array, optional): Sizes as Cettire writes them ("M", "42", "75CM").
- `colors` (array, optional): Colours as Cettire writes them ("Black", "Multi").
- `country` (string, optional): The shipping country, as a code (IN, US, GB) from Cettire's location picker: prices and currency are those of that country.
- `on_sale` (boolean, optional): Only the products reduced from their original price (Cettire's Sale).
- `designers` (array, optional): Designer names as Cettire writes them ("Gucci", "Saint Laurent"). Several are alternatives.
- `department` (string, optional): Department to search in. Default: all.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer, required)
- `currency` (string, required): ISO 4217 code of every price.
- `has_next_page` (boolean, required)
- `ships_to` (string, optional): The shipping country of the location picker.

## FAQ

### What does "Search Cettire products" do?

Search Cettire, the luxury fashion store, by free text, with its filters: department (women, men, kids), designers, sizes, colours and sale items only. Returns one page of results (48 a page) in Cettire's relevance order: total, has_next_page, currency and items (id, url, name, brand, price, list_price struck through when reduced, currency, images, category, final_sale, ships_to). Prices are those of the shipping country chosen in Cettire's location picker (country, India by default), duties included as the site states, in the currency the site uses for that country (US dollars for India). An empty list means Cettire found no product for the query.

### How do I automatically search Cettire products on cettire.com?

Ask an AI agent connected to Reduck to run reduck/cettire.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cettire.com/search-products

### Is there a cettire.com API to search Cettire products?

You do not need one. "Search Cettire products" drives the real cettire.com pages in a browser, so it works whether or not cettire.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sizes, colors, country, on_sale, designers, department.

### What does it return?

It returns page, items, query, total, currency, ships_to, has_next_page.

### Do I need to be logged in to cettire.com?

No. It only uses pages of cettire.com that are reachable without signing in.

### Does it change anything on cettire.com, or only read data?

It only reads. It looks things up on cettire.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cettire.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cettire.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cettire.com/search-products
