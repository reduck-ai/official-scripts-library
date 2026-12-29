# Search ARK products

Automatically search ARK products on ark.no. Search ark.no, the Norwegian bookshop ARK Bokhandel (books, games, toys, stationery), by free text or ISBN/EAN, with the site's own sorts and filters. Returns one page of up to 48 products: id, name, url, price in Norwegian kroner, the higher price beside it with its label (often the price in ARK's stores), the price for ARK-venn members when there is one, picture, stock online and for Klikk&Hent, expected dispatch, rating, badges, authors, publisher, format and language. price is always what a shopper who is not a member pays. shipping_price is 0 for products marked Fri frakt (free delivery), and null for the others, as the list shows no delivery price. When nothing matches, items is empty and suggested_items holds what the site proposes instead. Some words (for example puslespill) open a category of the site: its products are then returned, and url and heading say which. A word that opens a page with no products, such as gavekort, fails with an error that gives that page. Set includeFilters to get the filters of this search with their values.

- Site: ark.no
- Address: `reduck/ark.no/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ark.no/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ark.no/search-products
```

## Input

- `query` (string, required): Free text: a title, an author, a product, or an ISBN/EAN.
- `page` (integer, optional): Page of results, 48 products each. has_next_page says when to stop.
- `sort` (string, optional): The site's sorts: relevance (Mest relevant), popularity (Popularitet), price_asc (Pris: lav til høy), discount (Rabatt), newest (Nyeste utgivelsesår).
- `limit` (integer, optional): The most products to return from the page.
- `refinements` (array, optional): The site's filters as group:value, for example languages:Engelsk, format_codes:pocket or product_categories:boker. Take them from filters, with includeFilters, for the same query. Values of one group are alternatives; different groups all apply.
- `includeFilters` (boolean, optional): Also return the filters the site offers for this search, with their values and counts.

## Output

- `url` (string, required): The page the products come from: the search, or the category that the search opens.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters of this search. Empty without includeFilters.
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `suggested_items` (array, required): What the site proposes when nothing matches the search. Empty otherwise.
- `heading` (string | null, optional)

## FAQ

### What does "Search ARK products" do?

Search ark.no, the Norwegian bookshop ARK Bokhandel (books, games, toys, stationery), by free text or ISBN/EAN, with the site's own sorts and filters. Returns one page of up to 48 products: id, name, url, price in Norwegian kroner, the higher price beside it with its label (often the price in ARK's stores), the price for ARK-venn members when there is one, picture, stock online and for Klikk&Hent, expected dispatch, rating, badges, authors, publisher, format and language. price is always what a shopper who is not a member pays. shipping_price is 0 for products marked Fri frakt (free delivery), and null for the others, as the list shows no delivery price. When nothing matches, items is empty and suggested_items holds what the site proposes instead. Some words (for example puslespill) open a category of the site: its products are then returned, and url and heading say which. A word that opens a page with no products, such as gavekort, fails with an error that gives that page. Set includeFilters to get the filters of this search with their values.

### How do I automatically search ARK products on ark.no?

Ask an AI agent connected to Reduck to run reduck/ark.no/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ark.no/search-products

### Is there a ark.no API to search ARK products?

You do not need one. "Search ARK products" drives the real ark.no pages in a browser, so it works whether or not ark.no offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, refinements, includeFilters.

### What does it return?

It returns url, page, items, query, filters, heading, currency, has_next_page, total_results, suggested_items.

### Do I need to be logged in to ark.no?

No. It only uses pages of ark.no that are reachable without signing in.

### Does it change anything on ark.no, or only read data?

It only reads. It looks things up on ark.no and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ark.no/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ark.no/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ark.no/search-products
