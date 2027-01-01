# Search Classic Football Shirts products

Automatically search Classic Football Shirts products on classicfootballshirts.com. Search Classic Football Shirts (classicfootballshirts.com, the US store of vintage and current football shirts) by team, player, season or SKU, with the shop's sort orders, filters and price range. Returns one page of results: for each product its id and URL (Get Classic Football Shirts product takes both), SKU, name, condition, price, price before a discount, discount label and picture, plus the total, has_next_page and the filters this search offers, with the values that the filters input takes. For some words, such as the name of a team, the shop opens that team's page: its products are returned, with the sort and filters asked for, and redirected_to gives the page. In a search, the price range can keep a reduced product by its price before the discount. Prices are in the currency the store shows, US dollars in the United States; the shop has no place picker. A result shows no stock, delivery or rating, so these fields are null: Get Classic Football Shirts product gives the stock and the delivery. items is empty when nothing matches, and on a page past the last one.

- Site: classicfootballshirts.com
- Address: `reduck/classicfootballshirts.com/search-products`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/classicfootballshirts.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/classicfootballshirts.com/search-products
```

## Input

- `query` (string, required): Words to search: a team, a player, a season, a kind of product, or a SKU.
- `page` (integer, optional): Result page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: position (Featured), created_at (Recently Added), price_asc, price_desc, name_asc (Season Oldest), name_desc (Season Newest), name (Name).
- `limit` (integer, optional): Products per page, from the shop's own choices.
- `filters` (array, optional): Filters as id:value, from filters of an earlier call with the same query, for example size_product:M, era:1990s or prodcat:Very Good. Values of one filter are alternatives; different filters all apply.
- `price_max` (integer, optional): Highest price of the shop's price range, in the store's currency.
- `price_min` (integer, optional): Lowest price of the shop's price range, in the store's currency.

## Output

- `url` (string, required): The address of the page of results that was read.
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `total` (integer | null, required): The number of products the page states. Null when nothing matches.
- `filters` (array, required): The filters the page offers for these results. Empty when nothing matches.
- `has_next_page` (boolean, required)
- `redirected_to` (string | null, required): The title of the page the shop opened in place of a search, for example a team's page. Null for a search.

## FAQ

### What does "Search Classic Football Shirts products" do?

Search Classic Football Shirts (classicfootballshirts.com, the US store of vintage and current football shirts) by team, player, season or SKU, with the shop's sort orders, filters and price range. Returns one page of results: for each product its id and URL (Get Classic Football Shirts product takes both), SKU, name, condition, price, price before a discount, discount label and picture, plus the total, has_next_page and the filters this search offers, with the values that the filters input takes. For some words, such as the name of a team, the shop opens that team's page: its products are returned, with the sort and filters asked for, and redirected_to gives the page. In a search, the price range can keep a reduced product by its price before the discount. Prices are in the currency the store shows, US dollars in the United States; the shop has no place picker. A result shows no stock, delivery or rating, so these fields are null: Get Classic Football Shirts product gives the stock and the delivery. items is empty when nothing matches, and on a page past the last one.

### How do I automatically search Classic Football Shirts products on classicfootballshirts.com?

Ask an AI agent connected to Reduck to run reduck/classicfootballshirts.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/classicfootballshirts.com/search-products

### Is there a classicfootballshirts.com API to search Classic Football Shirts products?

You do not need one. "Search Classic Football Shirts products" drives the real classicfootballshirts.com pages in a browser, so it works whether or not classicfootballshirts.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, filters, price_max, price_min.

### What does it return?

It returns url, page, items, query, total, filters, has_next_page, redirected_to.

### Do I need to be logged in to classicfootballshirts.com?

No. It only uses pages of classicfootballshirts.com that are reachable without signing in.

### Does it change anything on classicfootballshirts.com, or only read data?

It only reads. It looks things up on classicfootballshirts.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/classicfootballshirts.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/classicfootballshirts.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/classicfootballshirts.com/search-products
