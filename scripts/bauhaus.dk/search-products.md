# Search BAUHAUS Denmark products

Automatically search BAUHAUS Denmark products on bauhaus.dk. Search bauhaus.dk by free text and get one page of results (40 a page) as the site lists them: name, URL, price in DKK, the price before a discount (Normalpris, or the lowest price of the last 30 days when the card shows a saving), the saving label, the card's badge (Kampagne, Restsalg, Specialtilbud…), the cart campaign when the badge is one (coupon, such as "Køb 3 for 999,96 kr."), picture, rating on 5, online stock line (for example "Online (16)" or "Sælges ikke online") and the store stock line ("I 19 varehuse"). A search with no match returns an empty list; a page past the last one returns an empty list too. Cards show no review count, delivery line or delivery place, so those fields are null; the search takes no postcode or country, as the site's search has no place picker other than a store choice.

- Site: bauhaus.dk
- Address: `reduck/bauhaus.dk/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.dk/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.dk/search-products
```

## Input

- `query` (string, required)
- `page` (integer, optional)

## Output

- `items` (array, required)
- `url` (string, optional)
- `page` (integer, optional)
- `query` (string, optional)
- `currency` (string, optional)

## FAQ

### What does "Search BAUHAUS Denmark products" do?

Search bauhaus.dk by free text and get one page of results (40 a page) as the site lists them: name, URL, price in DKK, the price before a discount (Normalpris, or the lowest price of the last 30 days when the card shows a saving), the saving label, the card's badge (Kampagne, Restsalg, Specialtilbud…), the cart campaign when the badge is one (coupon, such as "Køb 3 for 999,96 kr."), picture, rating on 5, online stock line (for example "Online (16)" or "Sælges ikke online") and the store stock line ("I 19 varehuse"). A search with no match returns an empty list; a page past the last one returns an empty list too. Cards show no review count, delivery line or delivery place, so those fields are null; the search takes no postcode or country, as the site's search has no place picker other than a store choice.

### How do I automatically search BAUHAUS Denmark products on bauhaus.dk?

Ask an AI agent connected to Reduck to run reduck/bauhaus.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.dk/search-products

### Is there a bauhaus.dk API to search BAUHAUS Denmark products?

You do not need one. "Search BAUHAUS Denmark products" drives the real bauhaus.dk pages in a browser, so it works whether or not bauhaus.dk offers an API for this.

### What information do I need to provide?

Required: query. Optional: page.

### What does it return?

It returns url, page, items, query, currency.

### Do I need to be logged in to bauhaus.dk?

No. It only uses pages of bauhaus.dk that are reachable without signing in.

### Does it change anything on bauhaus.dk, or only read data?

It only reads. It looks things up on bauhaus.dk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.dk/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.dk/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.dk/search-products
