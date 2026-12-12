# Search Mint Mobile devices

Automatically search Mint Mobile devices on mintmobile.com. Find the devices sold on mintmobile.com (phones or smartwatches) with the filters and the sort its shop offers: brand, promotion (discount, phone + plan deals), price range, and price low to high or high to low (phones only). Returns the matching devices in the shop's order, each with id, name, URL, image, price and price before a reduction as the card shows them, the monthly price line, the badge, and each colour with its stock, plus the filters the listing offers (pass their ids back in filters) and the number of devices found. Mint's shop has no free-text product search (its search box searches help articles), so there is no query. A combination of filters that matches nothing returns items empty. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the site stops serving its listing scripts to other browsers after a few loads.

- Site: mintmobile.com
- Address: `reduck/mintmobile.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/mintmobile.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/search-products
```

## Input

- `sort` (string, optional): Price lowest to highest (ascending) or highest to lowest (descending). Omit for the shop's own order. Only the cell-phones listing offers a sort.
- `limit` (integer, optional): Maximum number of devices to return, in the listing's order.
- `filters` (array, optional): Filters as group:value, from the filters of an earlier call, e.g. brand:Samsung, promotion:discount, price-range:small. Values of one group widen the list as on the site.
- `category` (string, optional): The shop listing to search: cell-phones or smartwatches.

## Output

- `url` (string, required)
- `items` (array, required)
- `total` (integer, required): How many devices the listing shows, before limit.
- `filters` (array, required)
- `category` (string, required)
- `sort` (string | null, optional)
- `categories` (array, optional)
- `applied_filters` (array, optional)

## FAQ

### What does "Search Mint Mobile devices" do?

Find the devices sold on mintmobile.com (phones or smartwatches) with the filters and the sort its shop offers: brand, promotion (discount, phone + plan deals), price range, and price low to high or high to low (phones only). Returns the matching devices in the shop's order, each with id, name, URL, image, price and price before a reduction as the card shows them, the monthly price line, the badge, and each colour with its stock, plus the filters the listing offers (pass their ids back in filters) and the number of devices found. Mint's shop has no free-text product search (its search box searches help articles), so there is no query. A combination of filters that matches nothing returns items empty. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): the site stops serving its listing scripts to other browsers after a few loads.

### How do I automatically search Mint Mobile devices on mintmobile.com?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/search-products

### Is there a mintmobile.com API to search Mint Mobile devices?

You do not need one. "Search Mint Mobile devices" drives the real mintmobile.com pages in a browser, so it works whether or not mintmobile.com offers an API for this.

### What information do I need to provide?

Optional: sort, limit, filters, category.

### What does it return?

It returns url, sort, items, total, filters, category, categories, applied_filters.

### Do I need to be logged in to mintmobile.com?

No. It only uses pages of mintmobile.com that are reachable without signing in.

### Does it change anything on mintmobile.com, or only read data?

It only reads. It looks things up on mintmobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/mintmobile.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/mintmobile.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/mintmobile.com/search-products
