# Search Typology products

Automatically search Typology products on typology.com. Search the products of Typology's French store (www.typology.com, EUR) by free text, as the search box of the site does. The site offers no filter, no sort and no next page: it shows the first 20 products that match, and limit keeps fewer. Returns the number of products that match in total, complete (false when the site shows fewer products than match), and items in the order of the site, each with its id, URL, name, subtitle, type, whether it is a bundle, its price as the card shows it (price_varies is true when the card says "from", because the variants have different prices), sticker, tags, rating, SKU, GTIN, picture and variants (GTIN, capacity, colour and price of each). items is empty when nothing matches.

- Site: typology.com
- Address: `reduck/typology.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/typology.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/typology.com/search-products
```

## Input

- `query` (string, required): Free-text search, for example serum, niacinamide or a product reference such as L62.
- `limit` (integer, optional): Maximum number of products to return, up to 20, the number the site shows.

## Output

- `items` (array, required): The products found, in the order of the site. Empty when nothing matches.
- `query` (string, required): The text searched.
- `complete` (boolean, required): True when items holds every product that matches.
- `currency` (string, required): ISO 4217 code of every price: EUR.
- `total_results` (integer, required): Number of products that match the query, as the site's search gives it. The site shows at most 20 of them.

## FAQ

### What does "Search Typology products" do?

Search the products of Typology's French store (www.typology.com, EUR) by free text, as the search box of the site does. The site offers no filter, no sort and no next page: it shows the first 20 products that match, and limit keeps fewer. Returns the number of products that match in total, complete (false when the site shows fewer products than match), and items in the order of the site, each with its id, URL, name, subtitle, type, whether it is a bundle, its price as the card shows it (price_varies is true when the card says "from", because the variants have different prices), sticker, tags, rating, SKU, GTIN, picture and variants (GTIN, capacity, colour and price of each). items is empty when nothing matches.

### How do I automatically search Typology products on typology.com?

Ask an AI agent connected to Reduck to run reduck/typology.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/typology.com/search-products

### Is there a typology.com API to search Typology products?

You do not need one. "Search Typology products" drives the real typology.com pages in a browser, so it works whether or not typology.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit.

### What does it return?

It returns items, query, complete, currency, total_results.

### Do I need to be logged in to typology.com?

No. It only uses pages of typology.com that are reachable without signing in.

### Does it change anything on typology.com, or only read data?

It only reads. It looks things up on typology.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/typology.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/typology.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/typology.com/search-products
