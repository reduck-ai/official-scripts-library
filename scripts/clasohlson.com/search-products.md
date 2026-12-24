# Search Clas Ohlson products

Automatically search Clas Ohlson products on clasohlson.com. Search Clas Ohlson (clasohlson.com) by free-text query, one page of results at a time (18 a page), in one of the site's sort orders. country chooses the store that delivers: Sweden (SE, the default), Norway (NO) or Finland (FI), each with its own language, prices and currency (SEK, NOK, EUR); another country fails with an error. Each result gives its article number, name, URL, brand, category, price and the struck-through price before a discount, the discount and campaign labels the card shows, the Club Clas price when there is one, its picture, whether it is in stock online, its star rating and review count, and ships_to, the country the page names. Returns the total count of matches and has_next_page. A query with no match returns an empty list.

- Site: clasohlson.com
- Address: `reduck/clasohlson.com/search-products`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/clasohlson.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/search-products
```

## Input

- `query` (string, required): Free-text search query, as typed in the site's search box. Words in the store's language match best: Swedish, or Norwegian and Finnish with country.
- `page` (integer, optional): Result page, from 1. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site: popular (Mest populär, the default), rating (Kundomdömen), newest (Senast inkommet), price_desc (Högsta pris), price_asc (Lägsta pris).
- `limit` (integer, optional): Keep only the first results of the page.
- `country` (string, optional): The country to deliver to, among those of the site's country picker: SE (Sweden, the default), NO (Norway) or FI (Finland). The search runs in that country's store, in its language and currency.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `sort` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Search Clas Ohlson products" do?

Search Clas Ohlson (clasohlson.com) by free-text query, one page of results at a time (18 a page), in one of the site's sort orders. country chooses the store that delivers: Sweden (SE, the default), Norway (NO) or Finland (FI), each with its own language, prices and currency (SEK, NOK, EUR); another country fails with an error. Each result gives its article number, name, URL, brand, category, price and the struck-through price before a discount, the discount and campaign labels the card shows, the Club Clas price when there is one, its picture, whether it is in stock online, its star rating and review count, and ships_to, the country the page names. Returns the total count of matches and has_next_page. A query with no match returns an empty list.

### How do I automatically search Clas Ohlson products on clasohlson.com?

Ask an AI agent connected to Reduck to run reduck/clasohlson.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/search-products

### Is there a clasohlson.com API to search Clas Ohlson products?

You do not need one. "Search Clas Ohlson products" drives the real clasohlson.com pages in a browser, so it works whether or not clasohlson.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country.

### What does it return?

It returns url, page, sort, items, query, currency, has_next_page, total_results.

### Do I need to be logged in to clasohlson.com?

No. It only uses pages of clasohlson.com that are reachable without signing in.

### Does it change anything on clasohlson.com, or only read data?

It only reads. It looks things up on clasohlson.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/clasohlson.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/clasohlson.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/clasohlson.com/search-products
