# Search Beats by Dre products

Automatically search Beats by Dre products on beatsbydre.com. Search Beats by Dre (www.beatsbydre.com) by free-text query. Returns the products of a page of results in items, each with its name, price and price before a discount, currency, pictures, availability, delivery, shipping price, the place the page names, and every color with its SKU and price. The price is that of the color the product page shows first. The site's search also lists articles and terms: they are in other_pages. total counts both, 30 per page; has_next_page says when to stop. country searches the store of another country of the site's list, in its language and currency; the US store by default. The site has no choice of postcode, and shows no rating, review, coupon or condition: these fields are null. Nothing found: items empty and total 0.

- Site: beatsbydre.com
- Address: `reduck/beatsbydre.com/search-products`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/beatsbydre.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/search-products
```

## Input

- `query` (string, required): Free-text search query, e.g. "studio".
- `page` (integer, optional): Result page (30 results per page, products and other pages together). has_next_page says when to stop.
- `limit` (integer, optional): Maximum number of products to return from the page. Default: all of them.
- `country` (string, optional): A country code (GB) to search the store of that country, from the site's country list: US, BR, CA, MX, BE, DE, ES, FR, IN, IE, IT, NL, AT, CH, SE, GB, AU, JP, KR, SG, HK, TW. Default: US.

## Output

- `page` (integer, required)
- `items` (array, required): The products of this page of results, in its order. Empty when it has none.
- `query` (string, required)
- `total` (integer | null, required): Results the site counts, products and other pages together.
- `other_pages` (array, required): The results that are not products (articles, terms), which the site lists in the same search.
- `has_next_page` (boolean, required)

## FAQ

### What does "Search Beats by Dre products" do?

Search Beats by Dre (www.beatsbydre.com) by free-text query. Returns the products of a page of results in items, each with its name, price and price before a discount, currency, pictures, availability, delivery, shipping price, the place the page names, and every color with its SKU and price. The price is that of the color the product page shows first. The site's search also lists articles and terms: they are in other_pages. total counts both, 30 per page; has_next_page says when to stop. country searches the store of another country of the site's list, in its language and currency; the US store by default. The site has no choice of postcode, and shows no rating, review, coupon or condition: these fields are null. Nothing found: items empty and total 0.

### How do I automatically search Beats by Dre products on beatsbydre.com?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/search-products

### Is there a beatsbydre.com API to search Beats by Dre products?

You do not need one. "Search Beats by Dre products" drives the real beatsbydre.com pages in a browser, so it works whether or not beatsbydre.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, limit, country.

### What does it return?

It returns page, items, query, total, other_pages, has_next_page.

### Do I need to be logged in to beatsbydre.com?

No. It only uses pages of beatsbydre.com that are reachable without signing in.

### Does it change anything on beatsbydre.com, or only read data?

It only reads. It looks things up on beatsbydre.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/beatsbydre.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/beatsbydre.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/beatsbydre.com/search-products
