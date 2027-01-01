# Search Cold Storage products

Automatically search Cold Storage products on coldstorage.com.sg. Searches the products of Cold Storage Singapore (coldstorage.com.sg), 30 at a time, with the sort of the site (default, brand, price; the site lists sold-out products last in each) and its brand, country of origin and category filters. Each product has its slug, link, name, price of one item in Singapore dollars, the price before the discount when the card shows one, the multi-buy offer in coupon (for example "Any 2 @ $5.00"), all its labels, whether it is in stock, its availability ("Sold Out", else the delivery line of the page), the delivery line of the site and its picture. The site shows no rating, review, condition, delivery price or delivery place: these fields are null. Also returns the number of products found and the values of each filter for this query: pass them back as brands, countries or categories. Pass next_cursor back as cursor, with the same query, sort and filters, for the next 30; it is null at the end of the list. A search or a set of filters that finds nothing returns an empty list. The price range slider of the site is not supported.

- Site: coldstorage.com.sg
- Address: `reduck/coldstorage.com.sg/search-products`
- Updated: 2026-12-30 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coldstorage.com.sg/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coldstorage.com.sg/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the search box of the site.
- `sort` (string, optional): The order of the site's Sort By menu: default (the site's relevance), brand A to Z, brand Z to A, price low to high, price high to low.
- `brands` (array, optional): Brand filter: values (or labels) from filters.brands of an earlier call with the same query.
- `cursor` (integer, optional): next_cursor of the previous call with the same query, sort and filters; 0 for the first 30 products.
- `countries` (array, optional): Country of origin filter: values from filters.countries.
- `categories` (array, optional): Category filter: values (or labels) from filters.categories.

## Output

- `url` (string, required)
- `sort` (string, required)
- `items` (array, required): Up to 30 products, in the order of the page.
- `query` (string, required)
- `filters` (object, required): The values the filter panel offers for this query.
- `next_cursor` (integer | null, required): Pass it as cursor for the next 30 products. Null at the end of the list.
- `total` (integer | null, optional): The number of products the site says it found, with the filters.

## FAQ

### What does "Search Cold Storage products" do?

Searches the products of Cold Storage Singapore (coldstorage.com.sg), 30 at a time, with the sort of the site (default, brand, price; the site lists sold-out products last in each) and its brand, country of origin and category filters. Each product has its slug, link, name, price of one item in Singapore dollars, the price before the discount when the card shows one, the multi-buy offer in coupon (for example "Any 2 @ $5.00"), all its labels, whether it is in stock, its availability ("Sold Out", else the delivery line of the page), the delivery line of the site and its picture. The site shows no rating, review, condition, delivery price or delivery place: these fields are null. Also returns the number of products found and the values of each filter for this query: pass them back as brands, countries or categories. Pass next_cursor back as cursor, with the same query, sort and filters, for the next 30; it is null at the end of the list. A search or a set of filters that finds nothing returns an empty list. The price range slider of the site is not supported.

### How do I automatically search Cold Storage products on coldstorage.com.sg?

Ask an AI agent connected to Reduck to run reduck/coldstorage.com.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coldstorage.com.sg/search-products

### Is there a coldstorage.com.sg API to search Cold Storage products?

You do not need one. "Search Cold Storage products" drives the real coldstorage.com.sg pages in a browser, so it works whether or not coldstorage.com.sg offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, brands, cursor, countries, categories.

### What does it return?

It returns url, sort, items, query, total, filters, next_cursor.

### Do I need to be logged in to coldstorage.com.sg?

No. It only uses pages of coldstorage.com.sg that are reachable without signing in.

### Does it change anything on coldstorage.com.sg, or only read data?

It only reads. It looks things up on coldstorage.com.sg and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coldstorage.com.sg/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coldstorage.com.sg/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coldstorage.com.sg/search-products
