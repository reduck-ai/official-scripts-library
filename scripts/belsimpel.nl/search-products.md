# Search Belsimpel products

Automatically search Belsimpel products on belsimpel.nl. Search Belsimpel.nl (Dutch phone and accessories shop) by free text. Returns every product the search page lists, in page order, with its name, URL, id for Get Belsimpel product, price in euros (the phone alone, without a subscription), picture, stock line as the page writes it (for example "Op voorraad", "Tijdelijk niet leverbaar") and the result group it is in (telefoons, accessoires_cases…). Pass country to get the prices for one of the 30 European countries Belsimpel delivers to; ships_to names the country the page is for, the Netherlands by default. Also returns the result groups with their counts; pass a group id as category to keep only that group, as the site's own category links do, and limit to cut the list. When nothing matches, items is empty and similar_items holds the products the page suggests with a similar name. Fails with cause "country_not_served" for a country Belsimpel does not deliver to.

- Site: belsimpel.nl
- Address: `reduck/belsimpel.nl/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/belsimpel.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/search-products
```

## Input

- `query` (string, required): Free-text search query, for example "iphone 16".
- `limit` (integer, optional): Return at most this many items. Omit for all the page lists.
- `country` (string, optional): The country to deliver to, as a two-letter code (for example NL, BE, DE, FR, GB). Prices follow its VAT. Belsimpel delivers to 30 European countries; another one is refused. The Netherlands when omitted.
- `category` (string, optional): A result group id from groups of an earlier call (for example telefoons, accessoires, accessoires_cases, accessoires_screenprotectors). Omit for all groups.

## Output

- `url` (string, required)
- `items` (array, required)
- `query` (string, required)
- `groups` (array, required)
- `complete` (boolean, required): False when limit cut the list.
- `currency` (string, required)
- `similar_items` (array, required): What the page suggests when nothing matches the query. Empty otherwise.
- `category` (string | null, optional)

## FAQ

### What does "Search Belsimpel products" do?

Search Belsimpel.nl (Dutch phone and accessories shop) by free text. Returns every product the search page lists, in page order, with its name, URL, id for Get Belsimpel product, price in euros (the phone alone, without a subscription), picture, stock line as the page writes it (for example "Op voorraad", "Tijdelijk niet leverbaar") and the result group it is in (telefoons, accessoires_cases…). Pass country to get the prices for one of the 30 European countries Belsimpel delivers to; ships_to names the country the page is for, the Netherlands by default. Also returns the result groups with their counts; pass a group id as category to keep only that group, as the site's own category links do, and limit to cut the list. When nothing matches, items is empty and similar_items holds the products the page suggests with a similar name. Fails with cause "country_not_served" for a country Belsimpel does not deliver to.

### How do I automatically search Belsimpel products on belsimpel.nl?

Ask an AI agent connected to Reduck to run reduck/belsimpel.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/search-products

### Is there a belsimpel.nl API to search Belsimpel products?

You do not need one. "Search Belsimpel products" drives the real belsimpel.nl pages in a browser, so it works whether or not belsimpel.nl offers an API for this.

### What information do I need to provide?

Required: query. Optional: limit, country, category.

### What does it return?

It returns url, items, query, groups, category, complete, currency, similar_items.

### Do I need to be logged in to belsimpel.nl?

No. It only uses pages of belsimpel.nl that are reachable without signing in.

### Does it change anything on belsimpel.nl, or only read data?

It only reads. It looks things up on belsimpel.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/belsimpel.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belsimpel.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/belsimpel.nl/search-products
