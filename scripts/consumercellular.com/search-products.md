# Search Consumer Cellular products

Automatically search Consumer Cellular products on consumercellular.com. Search the phones and devices Consumer Cellular (consumercellular.com) sells, with the filters of its device listing (brand, device type, screen size, 5G, eSIM, on sale) and its sort (price high to low, price low to high, A-Z), up to a limit. Each item is read as its tile shows it: name, brand, category, product id, URL, picture, price and struck-through regular price, monthly payment, the monthly service plan a watch or an alert device needs on top, stock flag (OUT OF STOCK, BACKORDER) and free shipping line. The filter slugs the shop offers come back in available_filters. The listing shows no rating, condition or delivery place, so these are null; get-product gives the condition. The shop keeps its Bring Your Own Device offer (product sim, no price) first in every sort when no filter removes it. The listing has no text query: the site's search box searches the whole site (help pages, devices no longer sold), not its products. An empty items list means no device matches the filters.

- Site: consumercellular.com
- Address: `reduck/consumercellular.com/search-products`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumercellular.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/search-products
```

## Input

- `sort` (string, optional): featured (the shop's default order), price-desc (price, high to low), price-asc (price, low to high) or a-z (name).
- `limit` (integer, optional): The most items to return.
- `filters` (array, optional): Filter slugs of the listing, as available_filters returns them, e.g. "Apple", "Smartwatches", "on-sale", "5g", "large". Filters of different groups all apply; within one group the shop keeps a device that matches any of them.

## Output

- `url` (string, required)
- `sort` (string, required)
- `items` (array, required): The devices in the listing's order. Empty when the shop says no device matches the filters.
- `total` (integer, required): How many devices the listing shows for these filters.
- `filters` (array, required)
- `complete` (boolean, required): False when limit cut the list.
- `available_filters` (array, required)

## FAQ

### What does "Search Consumer Cellular products" do?

Search the phones and devices Consumer Cellular (consumercellular.com) sells, with the filters of its device listing (brand, device type, screen size, 5G, eSIM, on sale) and its sort (price high to low, price low to high, A-Z), up to a limit. Each item is read as its tile shows it: name, brand, category, product id, URL, picture, price and struck-through regular price, monthly payment, the monthly service plan a watch or an alert device needs on top, stock flag (OUT OF STOCK, BACKORDER) and free shipping line. The filter slugs the shop offers come back in available_filters. The listing shows no rating, condition or delivery place, so these are null; get-product gives the condition. The shop keeps its Bring Your Own Device offer (product sim, no price) first in every sort when no filter removes it. The listing has no text query: the site's search box searches the whole site (help pages, devices no longer sold), not its products. An empty items list means no device matches the filters.

### How do I automatically search Consumer Cellular products on consumercellular.com?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/search-products

### Is there a consumercellular.com API to search Consumer Cellular products?

You do not need one. "Search Consumer Cellular products" drives the real consumercellular.com pages in a browser, so it works whether or not consumercellular.com offers an API for this.

### What information do I need to provide?

Optional: sort, limit, filters.

### What does it return?

It returns url, sort, items, total, filters, complete, available_filters.

### Do I need to be logged in to consumercellular.com?

No. It only uses pages of consumercellular.com that are reachable without signing in.

### Does it change anything on consumercellular.com, or only read data?

It only reads. It looks things up on consumercellular.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumercellular.com/search-products
