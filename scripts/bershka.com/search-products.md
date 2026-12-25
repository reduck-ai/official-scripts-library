# Search Bershka products

Automatically search Bershka products on bershka.com. Search Bershka France products by words, with colours, sizes, stock and prices in euros.

- Site: bershka.com
- Address: `reduck/bershka.com/search-products`
- Updated: 2026-12-24 (v7)
- Author: Reduck AI (reduck)

## About

Use it to find products and check sizes and prices. Each page gives 32 products with their colours, prices, old prices and sizes with stock state, plus the total number of results. It gives the first 224 results at most, in 7 pages. A search with no result gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bershka.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bershka.com/search-products
```

## Input

- `query` (string, required): Words to search for, as typed in the search box of the site, in the language of the country's store.
- `page` (integer, optional): Page of 32 results, 1 to 7 (the first 224 results). Use nextPage of the previous page.
- `country` (string, optional): Country to shop from and deliver to, as a two-letter code such as FR, ES, GB or TN: the store of that country, with its prices and currency. Default: France.

## Output

- `page` (integer, required)
- `items` (array, required): Results in the order of the site. A page covers 32 results and can hold fewer: the site does not show a product whose first colour is sold out.
- `query` (string, required)
- `total` (integer | null, required): Number of results the site gives for the search.
- `currency` (string, required): Currency of the prices, as an ISO code.
- `manItems` (integer | null, required): Number of results in the man section.
- `nextPage` (integer | null, required): Page to ask for next, or null when this page is the last one the script can give.
- `womanItems` (integer | null, required): Number of results in the woman section.

## FAQ

### What does "Search Bershka products" do?

Search the products of Bershka (bershka.com) by words, in the store of the country you give, with its prices and currency; the default is France. A page covers 32 results in the order of the site: the product id, name, link and picture, the price, the price before a reduction, the discount, the price announced for a coming sale, the stock label, and each colour with its price and its sizes with their offerId, length and stock state. Products that the site hides because they are sold out are left out, so a page can hold fewer than 32. It also gives the number of results in total and in the woman and man sections. Search in the language of the store. Use nextPage to get the next page; the script covers the first 224 results, in 7 pages. A search with no result gives an empty list and a total of 0. A country where Bershka does not sell online gives an error.

### How do I automatically search Bershka products on bershka.com?

Ask an AI agent connected to Reduck to run reduck/bershka.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bershka.com/search-products

### Is there a bershka.com API to search Bershka products?

You do not need one. "Search Bershka products" drives the real bershka.com pages in a browser, so it works whether or not bershka.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, country.

### What does it return?

It returns page, items, query, total, currency, manItems, nextPage, womanItems.

### Do I need to be logged in to bershka.com?

No. It only uses pages of bershka.com that are reachable without signing in.

### Does it change anything on bershka.com, or only read data?

It only reads. It looks things up on bershka.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bershka.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bershka.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bershka.com/search-products
