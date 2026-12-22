# Search Facebook Marketplace listings (signed out)

Automatically search Facebook Marketplace listings (signed out) on facebook.com. Search Facebook Marketplace by keyword as a signed-out visitor, with the site's filters: place, price range, sort order, condition, listing age, delivery method and availability. Returns each listing's id and link (which get-product takes), title, price and the price before a reduction, currency, photo, place, listing date, delivery methods and sold or pending status. Signed out, Facebook gives only the first page of results (about 15 to 25 listings); complete is false when it has more. Without a place, Facebook searches the city it places the browser's address in. An empty list means nothing matched. When Facebook sends the browser to its sign-in page, the run fails as blocked and should be retried from another browser.

- Site: facebook.com
- Address: `reduck/facebook.com/search-products`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/facebook.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/facebook.com/search-products
```

## Input

- `query` (string, required)
- `exact` (boolean, optional)
- `sortBy` (string, optional)
- `location` (string, optional): A Marketplace place as it appears in its links (nyc, la, sanfrancisco, chicago) or its numeric id. Omit to search the city Facebook places the browser in.
- `maxPrice` (integer, optional)
- `minPrice` (integer, optional)
- `availability` (string, optional): Facebook shows available listings by default.
- `itemCondition` (string, optional)
- `deliveryMethod` (string, optional)
- `daysSinceListed` (integer, optional)

## Output

- `items` (array, required)
- `complete` (boolean, required)
- `searchUrl` (string, required)
- `currency` (string | null, optional)

## FAQ

### What does "Search Facebook Marketplace listings (signed out)" do?

Search Facebook Marketplace by keyword as a signed-out visitor, with the site's filters: place, price range, sort order, condition, listing age, delivery method and availability. Returns each listing's id and link (which get-product takes), title, price and the price before a reduction, currency, photo, place, listing date, delivery methods and sold or pending status. Signed out, Facebook gives only the first page of results (about 15 to 25 listings); complete is false when it has more. Without a place, Facebook searches the city it places the browser's address in. An empty list means nothing matched. When Facebook sends the browser to its sign-in page, the run fails as blocked and should be retried from another browser.

### How do I automatically search Facebook Marketplace listings (signed out) on facebook.com?

Ask an AI agent connected to Reduck to run reduck/facebook.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/search-products

### Is there a facebook.com API to search Facebook Marketplace listings (signed out)?

You do not need one. "Search Facebook Marketplace listings (signed out)" drives the real facebook.com pages in a browser, so it works whether or not facebook.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: exact, sortBy, location, maxPrice, minPrice, availability, itemCondition, deliveryMethod, daysSinceListed.

### What does it return?

It returns items, complete, currency, searchUrl.

### Do I need to be logged in to facebook.com?

No. It only uses pages of facebook.com that are reachable without signing in.

### Does it change anything on facebook.com, or only read data?

It only reads. It looks things up on facebook.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/facebook.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/facebook.com/search-products
