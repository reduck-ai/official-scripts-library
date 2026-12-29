# Search ananas.rs products

Automatically search ananas.rs products on ananas.rs. Search the products of ananas.rs, Serbia's online marketplace, by free text, with the site's own sorts and filters: price range, brand, category, fast delivery, free delivery, reduced products, Ananas Global, and the other filters of its left column (colour, size, memory…). Returns one page of up to 48 results: id, name, url, seller, price in dinars, coupon (the voucher code on the card and what it saves), price before a discount, lowest price of the last 30 days, pictures, rating and review count, stock or delivery promise, badges and colours. Also returns the total, whether a next page exists, and the filters this search offers, whose values go back in brands, category or refinements. The same product is listed once per seller, each with its own id and price. The site stops at page 100. A search with no match returns an empty list. The site names no delivery place, so ships_to is null.

- Site: ananas.rs
- Address: `reduck/ananas.rs/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ananas.rs/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ananas.rs/search-products
```

## Input

- `query` (string, required): What to search for, for example "samsung galaxy". Serbian words match best.
- `page` (integer, optional): Result page, 48 products each.
- `sort` (string, optional): The site's sorts: recommended (Preporučeno), price_asc (Rastućoj ceni), price_desc (Opadajućoj ceni), newest (Najnovije).
- `limit` (integer, optional): The most products to return from this page, from its top.
- `brands` (array, optional): Only these brands, written as in filters.brands, for example "Samsung".
- `on_sale` (boolean, optional): Only reduced products (Proizvodi na popustu).
- `category` (string, optional): Only this category, as its path in filters.categories, for example "Telefoni i foto > Mobilni telefoni".
- `price_max` (number, optional): Highest price, in dinars (RSD).
- `price_min` (number, optional): Lowest price, in dinars (RSD).
- `refinements` (array, optional): Other filters of the left column, each as id:value, both taken from filters.refinements, for example "product.selectAttributes.InternalMemory:256 GB". Values of one filter are alternatives; different filters all apply.
- `ananas_global` (boolean, optional): Only products shipped from abroad (Ananas Global).
- `fast_delivery` (boolean, optional): Only products delivered within 48 hours (ā brzo).
- `free_delivery` (boolean, optional): Only products with free delivery (Besplatna dostava).

## Output

- `url` (string, required): The search on ananas.rs, before its filters.
- `page` (integer, required)
- `items` (array, required): The products, in the order of the site. Empty when nothing matches.
- `query` (string, required)
- `total` (integer, required): The count the site shows for this search.
- `filters` (object, required): The filters the site offers for this search, with the count of products of each value.
- `currency` (string, required): The currency of every price: Serbian dinars (RSD).
- `has_next_page` (boolean, required)

## FAQ

### What does "Search ananas.rs products" do?

Search the products of ananas.rs, Serbia's online marketplace, by free text, with the site's own sorts and filters: price range, brand, category, fast delivery, free delivery, reduced products, Ananas Global, and the other filters of its left column (colour, size, memory…). Returns one page of up to 48 results: id, name, url, seller, price in dinars, coupon (the voucher code on the card and what it saves), price before a discount, lowest price of the last 30 days, pictures, rating and review count, stock or delivery promise, badges and colours. Also returns the total, whether a next page exists, and the filters this search offers, whose values go back in brands, category or refinements. The same product is listed once per seller, each with its own id and price. The site stops at page 100. A search with no match returns an empty list. The site names no delivery place, so ships_to is null.

### How do I automatically search ananas.rs products on ananas.rs?

Ask an AI agent connected to Reduck to run reduck/ananas.rs/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ananas.rs/search-products

### Is there a ananas.rs API to search ananas.rs products?

You do not need one. "Search ananas.rs products" drives the real ananas.rs pages in a browser, so it works whether or not ananas.rs offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, brands, on_sale, category, price_max, price_min, refinements, ananas_global, fast_delivery, free_delivery.

### What does it return?

It returns url, page, items, query, total, filters, currency, has_next_page.

### Do I need to be logged in to ananas.rs?

No. It only uses pages of ananas.rs that are reachable without signing in.

### Does it change anything on ananas.rs, or only read data?

It only reads. It looks things up on ananas.rs and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ananas.rs/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ananas.rs/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ananas.rs/search-products
