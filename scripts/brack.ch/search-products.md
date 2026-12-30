# Search brack.ch products

Automatically search brack.ch products on brack.ch. Search the Swiss shop brack.ch: one page of up to 48 products in CHF, each with its article number, link, name, brand, price and price before a discount, what to do to pay less (a cashback, a bulk price, Brack Plus membership), pictures, the stock count its card shows, rating, review count, category, labels and EAN. Optional: a sort, manufacturers, and the kind of offer (promotion, clearance, cashback, bulk price, new...) as the site's filters, and the page. brack.ch's search always fills the page with its closest matches, so a search with no exact match still returns products; total_results is the count the site gives. Pass next_page back as page; it is null on the last page.

- Site: brack.ch
- Address: `reduck/brack.ch/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brack.ch/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brack.ch/search-products
```

## Input

- `query` (string, required): The search terms.
- `page` (integer, optional): The page, from 1; next_page of the previous call.
- `sort` (string, optional): The site's sort: rankasc (best results, the default), priceasc, pricedesc, newdesc, stockdesc, ratingdesc.
- `kinds` (array, optional): Kinds of offer, as the site's filter takes them: offer (promotions), trade (clearance), intropromotion, cashback, productBulkPrice (bulk prices), brackPlusPrice (a price for Brack Plus members), occassion (checked returns), new, sustainableAlternative.
- `manufacturers` (array, optional): Manufacturer names, as the site writes them (Apple, Samsung).

## Output

- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `next_page` (integer | null, required)
- `url` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search brack.ch products" do?

Search the Swiss shop brack.ch: one page of up to 48 products in CHF, each with its article number, link, name, brand, price and price before a discount, what to do to pay less (a cashback, a bulk price, Brack Plus membership), pictures, the stock count its card shows, rating, review count, category, labels and EAN. Optional: a sort, manufacturers, and the kind of offer (promotion, clearance, cashback, bulk price, new...) as the site's filters, and the page. brack.ch's search always fills the page with its closest matches, so a search with no exact match still returns products; total_results is the count the site gives. Pass next_page back as page; it is null on the last page.

### How do I automatically search brack.ch products on brack.ch?

Ask an AI agent connected to Reduck to run reduck/brack.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brack.ch/search-products

### Is there a brack.ch API to search brack.ch products?

You do not need one. "Search brack.ch products" drives the real brack.ch pages in a browser, so it works whether or not brack.ch offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, kinds, manufacturers.

### What does it return?

It returns url, page, items, query, currency, next_page, total_results.

### Do I need to be logged in to brack.ch?

No. It only uses pages of brack.ch that are reachable without signing in.

### Does it change anything on brack.ch, or only read data?

It only reads. It looks things up on brack.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brack.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brack.ch/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brack.ch/search-products
