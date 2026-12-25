# Search Famous Footwear products

Automatically search Famous Footwear products on famousfootwear.com. Search famousfootwear.com (US) by free text, with its sort, its gender and brand filters, one page of 48 results at a time. Returns query, page, total_results, has_next_page, url, currency and items: each product's id and URL (for Get Famous Footwear product), name, brand, price and the struck-through price when the card shows one, pictures, rating and review count, badges (Best Seller, Sale), its popularity line ("Popular! In 167 Carts"), its number of colors, and whether a promo code is excluded. Some brands only show their price in the cart: price is then null and price_in_cart true. A card shows no stock or delivery line, so availability, delivery and shipping_price are null; ships_to is null as the site ships across the US at one promise. A search with no match returns an empty list. Some queries open a brand or category page instead: the results are then that page's products, and url says which page.

- Site: famousfootwear.com
- Address: `reduck/famousfootwear.com/search-products`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/famousfootwear.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/famousfootwear.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `page` (integer, optional): Result page, 48 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order, as the site's sort menu offers it: relevance, top_rated, newest, price_desc (high to low), price_asc (low to high), percent_off, style_name.
- `brand` (array, optional): Brand filter values as the site's Brand filter writes them, e.g. "Nike", "Crocs".
- `gender` (array, optional): Gender filter values as the site's Gender filter writes them, e.g. "Men's", "Women's", "Boys'", "Girls'".

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer, required)
- `corrected_query` (string | null, optional)

## FAQ

### What does "Search Famous Footwear products" do?

Search famousfootwear.com (US) by free text, with its sort, its gender and brand filters, one page of 48 results at a time. Returns query, page, total_results, has_next_page, url, currency and items: each product's id and URL (for Get Famous Footwear product), name, brand, price and the struck-through price when the card shows one, pictures, rating and review count, badges (Best Seller, Sale), its popularity line ("Popular! In 167 Carts"), its number of colors, and whether a promo code is excluded. Some brands only show their price in the cart: price is then null and price_in_cart true. A card shows no stock or delivery line, so availability, delivery and shipping_price are null; ships_to is null as the site ships across the US at one promise. A search with no match returns an empty list. Some queries open a brand or category page instead: the results are then that page's products, and url says which page.

### How do I automatically search Famous Footwear products on famousfootwear.com?

Ask an AI agent connected to Reduck to run reduck/famousfootwear.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/famousfootwear.com/search-products

### Is there a famousfootwear.com API to search Famous Footwear products?

You do not need one. "Search Famous Footwear products" drives the real famousfootwear.com pages in a browser, so it works whether or not famousfootwear.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, gender.

### What does it return?

It returns url, page, items, query, currency, has_next_page, total_results, corrected_query.

### Do I need to be logged in to famousfootwear.com?

No. It only uses pages of famousfootwear.com that are reachable without signing in.

### Does it change anything on famousfootwear.com, or only read data?

It only reads. It looks things up on famousfootwear.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/famousfootwear.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/famousfootwear.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/famousfootwear.com/search-products
