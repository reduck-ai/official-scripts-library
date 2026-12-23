# Search Google Shopping offers

Automatically search Google Shopping offers on google.com. Search Google Shopping in the country and language you choose, and get the products with their price, seller and rating.

- Site: google.com
- Address: `reduck/google.com/search-offers`
- Updated: 2026-12-19 (v21)
- Author: Reduck AI (reduck)

## About

Use it to compare prices across stores or to see which products show for a search. You get every product card in page order, and every filter the page offers (stores, price, condition, category, sort order), so you can narrow the search. Give a product to Get Google Shopping product for the offer of each store, the price history and the reviews. Results can change from one search to the next. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/google.com/search-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/google.com/search-offers
```

## Input

- `query` (string, required): What to search for, as typed in Google. A refinement's own query replaces it (stores and categories are added to the words).
- `gl` (string, optional): Country whose stores and prices Google shows, as a two-letter code (us, gb, de, fr...).
- `hl` (string, optional): Language of the page, as a Google language code (en, de, fr...).
- `shoprs` (string, optional): Filter token of a refinement or sort order, from filters[].shoprs of an earlier answer, passed with that refinement's query. Omit for no filter.

## Output

- `url` (string, required): The results page that was read.
- `items` (array, required): The cards in page order: the Sponsored products row (sponsored true) and the regular cards. Empty when Google shows none.
- `query` (string, required)
- `filters` (array, required): Every refinement the page offers, in page order: the side panel, the chips above the results and the sort order.

## FAQ

### What does "Search Google Shopping offers" do?

Search Google Shopping (the Shopping tab of Google Search) for products, in the country and language you choose, and get one results page: every card in page order, the Sponsored products row first (sponsored true) and then the regular cards, plus every refinement the page offers (stores, price bands, condition, category, features, sort order), each with the query and filter token that applies it. A card gives its name, price and struck-through price as shown, price notes such as Pre-owned, seller, delivery and returns lines, rating, review count, badges and picture. A sponsored card also gives its link to the store's page, the store's website, the id the store gives Google for the item (a SKU, a TCIN at Target; not always the id the store's site takes) and the offer it shows (a promo code, or an offer that needs none). A regular card has no store link on the results page: pass its product_id and catalog_id, with the same query and shoprs, to Get Google Shopping offers for the offers of the stores that sell it, with their links, the price history and the reviews. Google does not show every browser the same cards: run Get Google Shopping offers in the same browser as this search (open_browser, then both scripts with its browserId). Pass a refinement's query and shoprs to search with it; refinements chain. The Sponsored products row follows where the browser is, not gl. Google can show wrong prices and products of other brands than the one searched, with nothing on the page that says so. items is empty only when Google says that nothing matches. In a country where Google has no Shopping tab (for example Kenya or Peru), the run fails with cause no_shopping: search the shops of that country instead.

### How do I automatically search Google Shopping offers on google.com?

Ask an AI agent connected to Reduck to run reduck/google.com/search-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/google.com/search-offers

### Is there a google.com API to search Google Shopping offers?

You do not need one. "Search Google Shopping offers" drives the real google.com pages in a browser, so it works whether or not google.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: gl, hl, shoprs.

### What does it return?

It returns url, items, query, filters.

### Do I need to be logged in to google.com?

No. It only uses pages of google.com that are reachable without signing in.

### Does it change anything on google.com, or only read data?

It only reads. It looks things up on google.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/google.com/search-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/google.com/search-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/google.com/search-offers
