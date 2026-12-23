# Search GAME (game.co.uk) products

Automatically search GAME (game.co.uk) products on game.co.uk. Search GAME UK (game.co.uk) by free text, with its sort orders and paging (59 results a page). Returns the total count GAME gives and one page of products: id, product id, URL, name, brand, format or variant, price, the price before a discount, the Frasers Plus member price when shown, badges such as "Up to 30% Off", and the picture. Prices are in pounds (GBP). GAME's search list shows no rating, stock or delivery, so these are null. A search with no match returns an empty list.

- Site: game.co.uk
- Address: `reduck/game.co.uk/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/game.co.uk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/game.co.uk/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)
- `sort` (string, optional): rank = Most Popular, recent = New In, discountvalue_desc = Discount £ (High to Low), discountpercent_desc = Discount % (High To Low), price_asc, price_desc, brand_asc, brand_desc.

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `total` (number | null, optional)
- `currency` (string, optional)

## FAQ

### What does "Search GAME (game.co.uk) products" do?

Search GAME UK (game.co.uk) by free text, with its sort orders and paging (59 results a page). Returns the total count GAME gives and one page of products: id, product id, URL, name, brand, format or variant, price, the price before a discount, the Frasers Plus member price when shown, badges such as "Up to 30% Off", and the picture. Prices are in pounds (GBP). GAME's search list shows no rating, stock or delivery, so these are null. A search with no match returns an empty list.

### How do I automatically search GAME (game.co.uk) products on game.co.uk?

Ask an AI agent connected to Reduck to run reduck/game.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/game.co.uk/search-products

### Is there a game.co.uk API to search GAME (game.co.uk) products?

You do not need one. "Search GAME (game.co.uk) products" drives the real game.co.uk pages in a browser, so it works whether or not game.co.uk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort.

### What does it return?

It returns url, page, items, query, total, currency.

### Do I need to be logged in to game.co.uk?

No. It only uses pages of game.co.uk that are reachable without signing in.

### Does it change anything on game.co.uk, or only read data?

It only reads. It looks things up on game.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/game.co.uk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/game.co.uk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/game.co.uk/search-products
