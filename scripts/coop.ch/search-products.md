# Search coop.ch products

Automatically search coop.ch products on coop.ch. Search the online supermarket of Coop Switzerland (coop.ch) by free text, with the site's sort orders and filters (on promotion, available online, organic, diet, brand, label). Returns one page of 15, 30 or 60 results with the total count: each product's article number, link, name, brand, pack size, price and unit price in Swiss francs (CHF), the price before a reduction, the promotion as the card writes it ("33%", "30% ab 2"), rating, review count, labels, picture, whether it can be ordered online, and the card's line when it cannot. Also returns the filters the page offers, each with the id to pass back in filters; coop.ch applies filters to the first page only, so a filtered search has no page 2 (ask for 60 results). Coop sends some queries (a category word such as wein) to a category page: the results are then that category's products, with its link in url. A card shows no delivery line, condition or place, so those fields are null. A search with no match returns an empty list. Texts are in German, or in French, Italian or English with language.

- Site: coop.ch
- Address: `reduck/coop.ch/search-products`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/coop.ch/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/coop.ch/search-products
```

## Input

- `query` (string, required): What to search for, for example kaffee, or an article number.
- `page` (integer, optional): The page of results, from 1.
- `sort` (string, optional): The site's sort orders: relevance, best rated, name, brand, price, unit price (basePrice), highest discount (specialOffers), organic first (bio), bestsellers (mostlyBought).
- `filters` (array, optional): Filters by their id, as filters of an earlier call gives them: specialOfferFacet:true (on promotion), availableOnline:true, bioFacet:true, petBrand:Tchibo (a brand). Several values of one group widen it. First page only.
- `language` (string, optional): The language of the shop's texts.
- `page_size` (integer, optional): Results per page, as the site offers them.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `title` (string | null, optional)
- `range_promotions` (array, optional): Promotions on a whole range that the page shows among its products, for example 20% ab 2 on all the rice of a brand. Each counts in total_results.

## FAQ

### What does "Search coop.ch products" do?

Search the online supermarket of Coop Switzerland (coop.ch) by free text, with the site's sort orders and filters (on promotion, available online, organic, diet, brand, label). Returns one page of 15, 30 or 60 results with the total count: each product's article number, link, name, brand, pack size, price and unit price in Swiss francs (CHF), the price before a reduction, the promotion as the card writes it ("33%", "30% ab 2"), rating, review count, labels, picture, whether it can be ordered online, and the card's line when it cannot. Also returns the filters the page offers, each with the id to pass back in filters; coop.ch applies filters to the first page only, so a filtered search has no page 2 (ask for 60 results). Coop sends some queries (a category word such as wein) to a category page: the results are then that category's products, with its link in url. A card shows no delivery line, condition or place, so those fields are null. A search with no match returns an empty list. Texts are in German, or in French, Italian or English with language.

### How do I automatically search coop.ch products on coop.ch?

Ask an AI agent connected to Reduck to run reduck/coop.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.ch/search-products

### Is there a coop.ch API to search coop.ch products?

You do not need one. "Search coop.ch products" drives the real coop.ch pages in a browser, so it works whether or not coop.ch offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, filters, language, page_size.

### What does it return?

It returns url, page, items, query, title, filters, currency, has_next_page, total_results, range_promotions.

### Do I need to be logged in to coop.ch?

No. It only uses pages of coop.ch that are reachable without signing in.

### Does it change anything on coop.ch, or only read data?

It only reads. It looks things up on coop.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/coop.ch/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/coop.ch/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/coop.ch/search-products
