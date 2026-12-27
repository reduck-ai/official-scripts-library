# Search Baldai1.lt products

Automatically search Baldai1.lt products on baldai1.lt. Search Baldai1.lt, a Lithuanian furniture shop, by free text, in Lithuanian or English, with its sort orders, a price range and its filters. Returns one page of up to 48 products (product_id, url, name, price, picture, delivery time, badges, dimensions, links of the other colours), the number of products found (the site counts 1000 at most), has_next_page, and in refinements the filters this search offers, whose values the refinements argument takes. The site shows no rating in its search results: Get Baldai1.lt product gives it. Prices are in euros and delivery in Lithuania is free. A search that matches nothing, or a page past the last one, returns an empty list.

- Site: baldai1.lt
- Address: `reduck/baldai1.lt/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/baldai1.lt/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/baldai1.lt/search-products
```

## Input

- `query` (string, required): Free-text search query, in the language of the language argument, or a product code.
- `page` (integer, optional): Result page, 48 products a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order. Omit for the best match first.
- `language` (string, optional): Language of the site: lt (Lithuanian) or en (English).
- `price_max` (integer, optional): Maximum price in euros.
- `price_min` (integer, optional): Minimum price in euros.
- `refinements` (array, optional): Filters as group:value, taken from refinements of an earlier call for the same query, for example 72:428 (beds). A filter with a range, such as the length in cm, takes group:min-max, for example 4:180-220. Values of one group are combined.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `refinements` (array, required): The filters this search offers.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The number of products the site says it found, 1000 at most.

## FAQ

### What does "Search Baldai1.lt products" do?

Search Baldai1.lt, a Lithuanian furniture shop, by free text, in Lithuanian or English, with its sort orders, a price range and its filters. Returns one page of up to 48 products (product_id, url, name, price, picture, delivery time, badges, dimensions, links of the other colours), the number of products found (the site counts 1000 at most), has_next_page, and in refinements the filters this search offers, whose values the refinements argument takes. The site shows no rating in its search results: Get Baldai1.lt product gives it. Prices are in euros and delivery in Lithuania is free. A search that matches nothing, or a page past the last one, returns an empty list.

### How do I automatically search Baldai1.lt products on baldai1.lt?

Ask an AI agent connected to Reduck to run reduck/baldai1.lt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baldai1.lt/search-products

### Is there a baldai1.lt API to search Baldai1.lt products?

You do not need one. "Search Baldai1.lt products" drives the real baldai1.lt pages in a browser, so it works whether or not baldai1.lt offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, language, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, refinements, has_next_page, total_results.

### Do I need to be logged in to baldai1.lt?

No. It only uses pages of baldai1.lt that are reachable without signing in.

### Does it change anything on baldai1.lt, or only read data?

It only reads. It looks things up on baldai1.lt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/baldai1.lt/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baldai1.lt/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/baldai1.lt/search-products
