# Search Acme Tools products

Automatically search Acme Tools products on acmetools.com. Search Acme Tools (acmetools.com), the US tool shop, by free text or SKU, one page at a time, in the shop's order: name, SKU, link (Get Acme Tools product takes it), price and price before the discount, promo code or cart discount, stock line, free shipping, rating and review count, picture, badges (Price Drop, Clearance, New Item) and promotions such as a free battery. Optional: the site's sort order, the page size, a brand, a price range, only products ready to ship, only discounts and deals. When the site opens a product page instead of results, as for an exact SKU, that product is the only item. A search with no match returns an empty list. price is null for a product whose price the shop shows only in the cart; price_text then gives the words of the page. A search page names no delivery place and shows no delivery date.

- Site: acmetools.com
- Address: `reduck/acmetools.com/search-products`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acmetools.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acmetools.com/search-products
```

## Input

- `query` (string, required): Free text or a SKU, for example "cordless drill".
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): The site's sort order. Omit for its default.
- `brand` (string, optional): One brand, written as the site's brand filter writes it, for example "Milwaukee".
- `limit` (integer, optional): Products per page, as the site offers them.
- `on_deal` (boolean, optional): Only the products of the site's Discounts & Deals filter.
- `price_max` (number, optional): Highest price, in US dollars.
- `price_min` (number, optional): Lowest price, in US dollars.
- `ready_to_ship` (boolean, optional): Only the products of the site's Ready to Ship filter.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `has_next_page` (boolean, required)
- `total` (integer | null, optional)
- `ratings_loaded` (boolean, optional): False when the site's ratings did not load in time: a null rating then does not mean that no one rated the product.

## FAQ

### What does "Search Acme Tools products" do?

Search Acme Tools (acmetools.com), the US tool shop, by free text or SKU, one page at a time, in the shop's order: name, SKU, link (Get Acme Tools product takes it), price and price before the discount, promo code or cart discount, stock line, free shipping, rating and review count, picture, badges (Price Drop, Clearance, New Item) and promotions such as a free battery. Optional: the site's sort order, the page size, a brand, a price range, only products ready to ship, only discounts and deals. When the site opens a product page instead of results, as for an exact SKU, that product is the only item. A search with no match returns an empty list. price is null for a product whose price the shop shows only in the cart; price_text then gives the words of the page. A search page names no delivery place and shows no delivery date.

### How do I automatically search Acme Tools products on acmetools.com?

Ask an AI agent connected to Reduck to run reduck/acmetools.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acmetools.com/search-products

### Is there a acmetools.com API to search Acme Tools products?

You do not need one. "Search Acme Tools products" drives the real acmetools.com pages in a browser, so it works whether or not acmetools.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brand, limit, on_deal, price_max, price_min, ready_to_ship.

### What does it return?

It returns url, page, items, query, total, has_next_page, ratings_loaded.

### Do I need to be logged in to acmetools.com?

No. It only uses pages of acmetools.com that are reachable without signing in.

### Does it change anything on acmetools.com, or only read data?

It only reads. It looks things up on acmetools.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acmetools.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acmetools.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acmetools.com/search-products
