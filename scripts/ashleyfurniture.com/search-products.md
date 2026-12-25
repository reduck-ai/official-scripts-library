# Search Ashley Furniture products

Automatically search Ashley Furniture products on ashleyfurniture.com. Search Ashley Furniture (ashleyfurniture.com) by free text, with the store's sort orders and filters. Returns one page of up to 48 results, each with its name, link, item number, price, regular price when it is reduced, picture, colours with their own link and price, badges, rating and review count. Prices depend on the delivery ZIP code: zipCode sets it, and ships_to gives the one the store used. When the colours of a product have different prices, price is the lowest and price_max the highest, as the store shows them. refinements lists the filters this search offers: pass them back as name:value. For words that match nothing Ashley can still show its best sellers as results. Some words open a category page instead of results (for example clearance): its products are returned, 30 a page and without refinements; words that open a page with no products (for example credit card) end in an error that gives its address. items is empty past the last page.

- Site: ashleyfurniture.com
- Address: `reduck/ashleyfurniture.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ashleyfurniture.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ashleyfurniture.com/search-products
```

## Input

- `query` (string, required): Free-text search words, for example "leather sofa", or an item number.
- `page` (integer, optional): Page of results. has_next_page says when to stop.
- `sort` (string, optional): Sort order offered by the store.
- `limit` (integer, optional): Maximum number of items to return from the page. Default: all of them.
- `zipCode` (string, optional): US ZIP code to deliver to: prices depend on it. Default: the one the store gives the browser, else 10001.
- `refinements` (array, optional): Filters, each as name:value from the refinements of an earlier search, for example "facetNavColor:Brown". Values of one filter are alternatives; different filters all apply.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `title` (string | null, required): The heading of the page. Null when nothing matches.
- `currency` (string, required)
- `ships_to` (string | null, required): The delivery place as the page names it, for example "Delivering to 10001".
- `refinements` (array, required): The filters this search offers.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)

## FAQ

### What does "Search Ashley Furniture products" do?

Search Ashley Furniture (ashleyfurniture.com) by free text, with the store's sort orders and filters. Returns one page of up to 48 results, each with its name, link, item number, price, regular price when it is reduced, picture, colours with their own link and price, badges, rating and review count. Prices depend on the delivery ZIP code: zipCode sets it, and ships_to gives the one the store used. When the colours of a product have different prices, price is the lowest and price_max the highest, as the store shows them. refinements lists the filters this search offers: pass them back as name:value. For words that match nothing Ashley can still show its best sellers as results. Some words open a category page instead of results (for example clearance): its products are returned, 30 a page and without refinements; words that open a page with no products (for example credit card) end in an error that gives its address. items is empty past the last page.

### How do I automatically search Ashley Furniture products on ashleyfurniture.com?

Ask an AI agent connected to Reduck to run reduck/ashleyfurniture.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ashleyfurniture.com/search-products

### Is there a ashleyfurniture.com API to search Ashley Furniture products?

You do not need one. "Search Ashley Furniture products" drives the real ashleyfurniture.com pages in a browser, so it works whether or not ashleyfurniture.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, zipCode, refinements.

### What does it return?

It returns url, page, items, query, title, currency, ships_to, refinements, has_next_page, total_results.

### Do I need to be logged in to ashleyfurniture.com?

No. It only uses pages of ashleyfurniture.com that are reachable without signing in.

### Does it change anything on ashleyfurniture.com, or only read data?

It only reads. It looks things up on ashleyfurniture.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ashleyfurniture.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ashleyfurniture.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ashleyfurniture.com/search-products
