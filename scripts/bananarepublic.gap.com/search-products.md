# Search Banana Republic products

Automatically search Banana Republic products on bananarepublic.gap.com. Search Banana Republic US products and get prices in US dollars, ratings, colors and the site's filters.

- Site: bananarepublic.gap.com
- Address: `reduck/bananarepublic.gap.com/search-products`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## About

Use it to find products on bananarepublic.gap.com and compare prices. A page has up to 200 products, with the total number of results and the filters the site offers for the search. To see the sizes of a product, pass it to the Get Banana Republic product script. A search with no match gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bananarepublic.gap.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/search-products
```

## Input

- `query` (string, required): Free text to search for, for example "linen shirt".
- `page` (integer, optional): Page of results, up to 200 products a page, starting at 1. Stop when hasNextPage is false.
- `sort` (string, optional): Sort order of the site: featured, newest first, price low to high, price high to low.
- `filters` (array, optional): Filters to apply. Each one is a filter name and one or more of its values, taken from the filters of an earlier search, for example {"name":"department","values":["Women"]}. Several values of one filter match any of them.
- `priceMax` (number | null, optional): Highest price in US dollars. Give it with priceMin.
- `priceMin` (number | null, optional): Lowest price in US dollars. Give it with priceMax.

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `totalPages` (integer | null, required)
- `hasNextPage` (boolean, required)
- `redirectUrl` (string | null, required)
- `totalResults` (integer | null, required)

## FAQ

### What does "Search Banana Republic products" do?

Search the Banana Republic US store (bananarepublic.gap.com) by free text, with the sort orders and filters of the site. Returns one page of up to 200 products as the site lists them: the product id, the id and link of the first color, the name, the price and list_price (the crossed-out price before a discount) in US dollars the card shows (those of its first color), the coupon (what to do to pay less than price, such as "Extra 20% off applied at checkout" or "Buy 2 or More, Save 30%"), the price range of all the colors, the rating, the review count, the number of colors, the pictures, the badges and offer lines shown on the card, and up to 5 colors with their own id, price, coupon and image. price never includes the coupon. Also returns the total number of results, the page count, whether a next page exists, and the filters the site offers for this search (department, size, color, fit and more), each value with its result count. A search with no match, or a page past the last one, returns an empty list. When Banana Republic sends a search term to another page (for example a help page), the list is empty and redirectUrl gives that page. Pass a productId or url to Get Banana Republic product to see the sizes and delivery.

### How do I automatically search Banana Republic products on bananarepublic.gap.com?

Ask an AI agent connected to Reduck to run reduck/bananarepublic.gap.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/search-products

### Is there a bananarepublic.gap.com API to search Banana Republic products?

You do not need one. "Search Banana Republic products" drives the real bananarepublic.gap.com pages in a browser, so it works whether or not bananarepublic.gap.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, priceMax, priceMin.

### What does it return?

It returns page, items, query, filters, totalPages, hasNextPage, redirectUrl, totalResults.

### Do I need to be logged in to bananarepublic.gap.com?

No. It only uses pages of bananarepublic.gap.com that are reachable without signing in.

### Does it change anything on bananarepublic.gap.com, or only read data?

It only reads. It looks things up on bananarepublic.gap.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bananarepublic.gap.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bananarepublic.gap.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bananarepublic.gap.com/search-products
