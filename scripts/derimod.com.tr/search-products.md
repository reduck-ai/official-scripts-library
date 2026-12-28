# Search Derimod products

Automatically search Derimod products on derimod.com.tr. Search derimod.com.tr (Turkey: leather jackets, shoes, bags, accessories) by free text, 48 products per page, with the sorts, the price range and the filters of its search page (gender, category, brand, size, colour, heel height, material, stock). Each product gives its id, handle and link (which Get Derimod product takes), name, price to pay and price before the discount in Turkish lira, discount, badges, campaigns, pictures and the links of its other colours. When the card shows a discounted price in the cart (Sepette İndirimli), price is that price and price_label says so. availability is the sold-out badge of the card, null when it has none: cards show no delivery line and no rating. Returns the result count and whether a next page exists. Set include_filters to get the values that filters takes. Texts are in Turkish, or in English with language en. A search with no match returns an empty list.

- Site: derimod.com.tr
- Address: `reduck/derimod.com.tr/search-products`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/derimod.com.tr/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/derimod.com.tr/search-products
```

## Input

- `query` (string, required): The words to search for, or a product code, for example deri ceket.
- `page` (integer, optional): The page of results, 48 products each.
- `sort` (string, optional): The site's sorts: relevance (Alaka), price_asc (low to high), price_desc (high to low).
- `limit` (integer, optional): The most products to return from the page.
- `filters` (array, optional): Filters of the search page, each as the filter value given by a search with include_filters, for example filter.p.m.custom.gender=Erkek or filter.v.availability=1 (in stock only).
- `language` (string, optional): The language of the site: Turkish or English. Search in that language.
- `maxPrice` (number, optional): Highest shelf price, in Turkish lira.
- `minPrice` (number, optional): Lowest shelf price, in Turkish lira.
- `include_filters` (boolean, optional): Also return the filters the site offers for this search.

## Output

- `url` (string, required)
- `items` (array, required)
- `page` (integer, optional)
- `query` (string, optional)
- `filters` (array, optional)
- `currency` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Derimod products" do?

Search derimod.com.tr (Turkey: leather jackets, shoes, bags, accessories) by free text, 48 products per page, with the sorts, the price range and the filters of its search page (gender, category, brand, size, colour, heel height, material, stock). Each product gives its id, handle and link (which Get Derimod product takes), name, price to pay and price before the discount in Turkish lira, discount, badges, campaigns, pictures and the links of its other colours. When the card shows a discounted price in the cart (Sepette İndirimli), price is that price and price_label says so. availability is the sold-out badge of the card, null when it has none: cards show no delivery line and no rating. Returns the result count and whether a next page exists. Set include_filters to get the values that filters takes. Texts are in Turkish, or in English with language en. A search with no match returns an empty list.

### How do I automatically search Derimod products on derimod.com.tr?

Ask an AI agent connected to Reduck to run reduck/derimod.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/derimod.com.tr/search-products

### Is there a derimod.com.tr API to search Derimod products?

You do not need one. "Search Derimod products" drives the real derimod.com.tr pages in a browser, so it works whether or not derimod.com.tr offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, language, maxPrice, minPrice, include_filters.

### What does it return?

It returns url, page, items, query, filters, currency, has_next_page, total_results.

### Do I need to be logged in to derimod.com.tr?

No. It only uses pages of derimod.com.tr that are reachable without signing in.

### Does it change anything on derimod.com.tr, or only read data?

It only reads. It looks things up on derimod.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/derimod.com.tr/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/derimod.com.tr/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/derimod.com.tr/search-products
