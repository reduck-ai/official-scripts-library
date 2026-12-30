# Search BigBadToyStore products

Automatically search BigBadToyStore products on bigbadtoystore.com. Search BigBadToyStore (action figures, statues, collectibles) by free text, with the shop's sort orders, page size, its stock filters (in stock, pre-order, sold out, waitlist, on sale) and its filters by id (brand, company, product type, department, theme, series, scale; the ids are in the shop's own links, e.g. Brand=1971 for Transformers). Returns one page of results in items: url (for get-product), product and variation ids, name, maker, price in US dollars, status (IN STOCK, PRE-ORDER, SOLD OUT...), whether the card shows ON SALE and its discount (SAVE 85%), and the picture. Result cards show no struck-through price, rating or delivery: those fields are null. has_next_page says when to stop. A search with no match returns items empty with the shop's notice in empty_message.

- Site: bigbadtoystore.com
- Address: `reduck/bigbadtoystore.com/search-products`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bigbadtoystore.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bigbadtoystore.com/search-products
```

## Input

- `page` (integer, optional): Result page.
- `sort` (string, optional): Relevance, New (New and Popular), PriceHighToLow, PriceLowToHigh, Discount (Discount: High To Low).
- `brand` (integer, optional): Brand id (Brand= in the shop's links, e.g. 1971 Transformers, 2308 Star Wars).
- `query` (string, optional): Free-text search. Leave it out to list every product that the filters keep.
- `scale` (integer, optional): Scale id, e.g. 72 for 1:12.
- `stock` (array, optional): The shop's stock filters. Default: in stock, pre-order, sold out and waitlist, as the shop's own search.
- `theme` (integer, optional): Theme id, e.g. 4932 Anime & Manga.
- `series` (integer, optional): Series id.
- `company` (integer, optional): Company (maker) id, e.g. 5 Hasbro.
- `page_size` (integer, optional): Results per page, as the shop's Per Page offers.
- `department` (integer, optional): Department id.
- `product_type` (integer, optional): Product type id, e.g. 43624 Action Figures.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `heading` (string | null, optional)
- `empty_message` (string | null, optional)

## FAQ

### What does "Search BigBadToyStore products" do?

Search BigBadToyStore (action figures, statues, collectibles) by free text, with the shop's sort orders, page size, its stock filters (in stock, pre-order, sold out, waitlist, on sale) and its filters by id (brand, company, product type, department, theme, series, scale; the ids are in the shop's own links, e.g. Brand=1971 for Transformers). Returns one page of results in items: url (for get-product), product and variation ids, name, maker, price in US dollars, status (IN STOCK, PRE-ORDER, SOLD OUT...), whether the card shows ON SALE and its discount (SAVE 85%), and the picture. Result cards show no struck-through price, rating or delivery: those fields are null. has_next_page says when to stop. A search with no match returns items empty with the shop's notice in empty_message.

### How do I automatically search BigBadToyStore products on bigbadtoystore.com?

Ask an AI agent connected to Reduck to run reduck/bigbadtoystore.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigbadtoystore.com/search-products

### Is there a bigbadtoystore.com API to search BigBadToyStore products?

You do not need one. "Search BigBadToyStore products" drives the real bigbadtoystore.com pages in a browser, so it works whether or not bigbadtoystore.com offers an API for this.

### What information do I need to provide?

Optional: page, sort, brand, query, scale, stock, theme, series, company, page_size, department, product_type.

### What does it return?

It returns url, page, items, heading, currency, empty_message, has_next_page.

### Do I need to be logged in to bigbadtoystore.com?

No. It only uses pages of bigbadtoystore.com that are reachable without signing in.

### Does it change anything on bigbadtoystore.com, or only read data?

It only reads. It looks things up on bigbadtoystore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bigbadtoystore.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigbadtoystore.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bigbadtoystore.com/search-products
