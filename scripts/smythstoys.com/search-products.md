# Search Smyths Toys products

Automatically search Smyths Toys products on smythstoys.com. Search the German store of Smyths Toys (smythstoys.com/de) by free text, with the site's sort orders and its filters (age, price range, brand, category), one page of 60 results at a time. Each result gives its id (the article number), URL, name, price in euros, the crossed-out earlier price and discount badge when the card shows them, the manufacturer's recommended price (UVP), other badges, picture and average rating. Also returns the total count, has_next_page, and the filters the page offers with the count of each option: pass an option back as written. A search with no match returns an empty list. When Smyths refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: smythstoys.com
- Address: `reduck/smythstoys.com/search-products`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/smythstoys.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/smythstoys.com/search-products
```

## Input

- `query` (string, required): Free-text search, as typed in the site's search box.
- `page` (integer, optional): Result page, 60 results a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order: score desc,bestsellerRating asc (Bestseller, the default), priceValue asc (price low to high), priceValue desc, rating asc, rating desc (best rated), creationDate_dt desc (newest).
- `brands` (array, optional): Brand filter (Marke): values of the filter brands from an earlier result, as written, for example "Batman".
- `age_ranges` (array, optional): Age filter (Alter): values of the filter ageRanges from an earlier result, as written, for example "6 - 8 Jahre".
- `categories` (array, optional): Category filter (Kategorie): values of the filter categoryNames_ss from an earlier result, as written.
- `price_ranges` (array, optional): Price filter (Preis): values of the filter priceRange from an earlier result, as written, for example "20€ - 49,99€".

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `sorts` (array, required)
- `filters` (array, required): The filters the page offers for this search, with the count of results of each option.
- `currency` (string, required): Currency of every price: EUR.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required)
- `spell_correction` (string | null, optional)

## FAQ

### What does "Search Smyths Toys products" do?

Search the German store of Smyths Toys (smythstoys.com/de) by free text, with the site's sort orders and its filters (age, price range, brand, category), one page of 60 results at a time. Each result gives its id (the article number), URL, name, price in euros, the crossed-out earlier price and discount badge when the card shows them, the manufacturer's recommended price (UVP), other badges, picture and average rating. Also returns the total count, has_next_page, and the filters the page offers with the count of each option: pass an option back as written. A search with no match returns an empty list. When Smyths refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically search Smyths Toys products on smythstoys.com?

Ask an AI agent connected to Reduck to run reduck/smythstoys.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smythstoys.com/search-products

### Is there a smythstoys.com API to search Smyths Toys products?

You do not need one. "Search Smyths Toys products" drives the real smythstoys.com pages in a browser, so it works whether or not smythstoys.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, brands, age_ranges, categories, price_ranges.

### What does it return?

It returns url, page, items, query, sorts, filters, currency, has_next_page, total_results, spell_correction.

### Do I need to be logged in to smythstoys.com?

No. It only uses pages of smythstoys.com that are reachable without signing in.

### Does it change anything on smythstoys.com, or only read data?

It only reads. It looks things up on smythstoys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/smythstoys.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/smythstoys.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/smythstoys.com/search-products
