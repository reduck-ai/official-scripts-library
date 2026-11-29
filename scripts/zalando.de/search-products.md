# Search Zalando products

Automatically search Zalando products on zalando.de. Search the Zalando Germany (zalando.de) catalogue by keywords, with the site's sort orders, its filter panel (category, size, brand, color, material, sale and the other filters the site offers) and a price range. Returns one page of up to 84 products, with the number that match and the number of pages: for each, its product id, name, brand, link, price and original price in euros, the price lines of its card (such as the lowest price of the last 30 days), the labels the site shows, whether it is sponsored, and its sizes with their size ids. Also returns the categories and the filter panel of the page, each value with the filter string to pass back in filters, the page that answered (Zalando can send a search to a category, such as women), and the filters the page did not apply. Names, labels and filter values come in German, or in English for a browser that prefers English, as the site serves them. A search with no match, or a page past the last one, returns an empty list and a message. An unknown filter value fails with a message that says so.

- Site: zalando.de
- Address: `reduck/zalando.de/search-products`
- Updated: 2026-11-28 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/zalando.de/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/zalando.de/search-products
```

## Input

- `query` (string, required): The words to search for, as typed in the Zalando search box (for example "black dress").
- `page` (integer, optional): The page of results, from 1. A page has up to 84 products.
- `sort` (string, optional): The order of the results: popularity (the site's default), newest, price_asc (lowest price first), price_desc (highest price first) or sale (largest discount first).
- `filters` (array, optional): Filters of the site's filter panel, each as the filter string that availableFilters or categories of a search gives, such as "color=black", "size=M", "sale=true" or "category=womens-clothing". Values of one filter are alternatives; different filters all apply. One category at most. Filter values and category names are the store's own ("color=noir" on zalando.fr): take them from a search without them.
- `priceMax` (number, optional): The highest price, in the store's currency. The site keeps a product when one of its sizes is in the range.
- `priceMin` (number, optional): The lowest price, in the store's currency. The site keeps a product when one of its sizes is in the range.

## Output

- `url` (string, required): The page that gave the results. Zalando can send a search to a category (such as women) or to another page.
- `page` (integer, required)
- `query` (string, required)
- `total` (integer | null, required): The number of products that match, as the site counts them. 0 when nothing matches.
- `message` (string | null, required): Why the list is empty, when it is empty.
- `products` (array, required)
- `orderedBy` (string | null, required): The order the site applied, as the site names it.
- `pageCount` (integer | null, required): The number of pages the site shows for this search. The site shows at most a few hundred pages, so they can hold fewer products than total. Null when the site gives no list.
- `categories` (array, required): The categories of the page: the ones the search is in (selected), and the ones below them, with their number of products. Pass a filter in filters to search in that category.
- `queryApplied` (boolean, required): False when the site dropped the words and lists the products of the page in url without them.
- `availableFilters` (array, required): The site's filter panel for this search. For options and toggles, pass the filter of a value in filters. For the price range, use priceMin and priceMax.
- `filtersNotApplied` (array, required): The filters, priceMin and priceMax that the page does not show as applied. Empty when the site applied them all.

## FAQ

### What does "Search Zalando products" do?

Search the Zalando Germany (zalando.de) catalogue by keywords, with the site's sort orders, its filter panel (category, size, brand, color, material, sale and the other filters the site offers) and a price range. Returns one page of up to 84 products, with the number that match and the number of pages: for each, its product id, name, brand, link, price and original price in euros, the price lines of its card (such as the lowest price of the last 30 days), the labels the site shows, whether it is sponsored, and its sizes with their size ids. Also returns the categories and the filter panel of the page, each value with the filter string to pass back in filters, the page that answered (Zalando can send a search to a category, such as women), and the filters the page did not apply. Names, labels and filter values come in German, or in English for a browser that prefers English, as the site serves them. A search with no match, or a page past the last one, returns an empty list and a message. An unknown filter value fails with a message that says so.

### How do I automatically search Zalando products on zalando.de?

Ask an AI agent connected to Reduck to run reduck/zalando.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.de/search-products

### Is there a zalando.de API to search Zalando products?

You do not need one. "Search Zalando products" drives the real zalando.de pages in a browser, so it works whether or not zalando.de offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, priceMax, priceMin.

### What does it return?

It returns url, page, query, total, message, products, orderedBy, pageCount, categories, queryApplied, availableFilters, filtersNotApplied.

### Do I need to be logged in to zalando.de?

No. It only uses pages of zalando.de that are reachable without signing in.

### Does it change anything on zalando.de, or only read data?

It only reads. It looks things up on zalando.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/zalando.de/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.de/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/zalando.de/search-products
