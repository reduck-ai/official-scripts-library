# Search OfferUp listings

Automatically search OfferUp listings on offerup.com. Search the local listings of OfferUp, the US second-hand marketplace, by free-text query, with the site's filters: distance, price range, condition and sort order. Returns up to limit listings with id, title, price in US dollars, URL, image, location, condition label and flags (local pickup, shipping), and the ZIP code and city the site searched around. OfferUp shows only listings near the location the browser holds (set with the location button of offerup.com); the script reads it and does not change it. Pass zipCode to require a place: when the browser holds another one, the script fails with a user error that names it. has_more is true when the site has more listings. A query with no match returns items empty.

- Site: offerup.com
- Address: `reduck/offerup.com/search-products`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/offerup.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/offerup.com/search-products
```

## Input

- `query` (string, required): Free-text search query.
- `sort` (string, optional): Sort order: best_match (Best match, the default), -posted (Recent first), distance (Closest first), price (Price low to high), -price (Price high to low).
- `limit` (integer, optional): Maximum number of listings to return. The site loads 50 listings at a time.
- `radius` (string, optional): Distance around the browser's OfferUp location, in miles. 80 is the site's Maximum.
- `zipCode` (string, optional): Optional US ZIP code the search must be around. OfferUp searches around the location the browser holds; when it is another ZIP code the script fails with a user error and searches nothing.
- `condition` (array, optional): Conditions to keep: NEW (New), OPEN_BOX (Open box), REFURBISHED (Reconditioned/Certified), USED (Used), BROKEN (For parts), OTHER (Other). Default: any condition.
- `price_max` (number, optional): Maximum price, in US dollars.
- `price_min` (number, optional): Minimum price, in US dollars.

## Output

- `url` (string, required): The search page on OfferUp.
- `zip` (string, required): The ZIP code the site searched around.
- `items` (array, required)
- `query` (string, required)
- `has_more` (boolean, required): True when the site has more listings than the ones returned.
- `location` (string, required): City and state the site searched around.

## FAQ

### What does "Search OfferUp listings" do?

Search the local listings of OfferUp, the US second-hand marketplace, by free-text query, with the site's filters: distance, price range, condition and sort order. Returns up to limit listings with id, title, price in US dollars, URL, image, location, condition label and flags (local pickup, shipping), and the ZIP code and city the site searched around. OfferUp shows only listings near the location the browser holds (set with the location button of offerup.com); the script reads it and does not change it. Pass zipCode to require a place: when the browser holds another one, the script fails with a user error that names it. has_more is true when the site has more listings. A query with no match returns items empty.

### How do I automatically search OfferUp listings on offerup.com?

Ask an AI agent connected to Reduck to run reduck/offerup.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/offerup.com/search-products

### Is there a offerup.com API to search OfferUp listings?

You do not need one. "Search OfferUp listings" drives the real offerup.com pages in a browser, so it works whether or not offerup.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: sort, limit, radius, zipCode, condition, price_max, price_min.

### What does it return?

It returns url, zip, items, query, has_more, location.

### Do I need to be logged in to offerup.com?

No. It only uses pages of offerup.com that are reachable without signing in.

### Does it change anything on offerup.com, or only read data?

It only reads. It looks things up on offerup.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/offerup.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/offerup.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/offerup.com/search-products
