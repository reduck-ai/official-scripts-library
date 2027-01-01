# Search Bijou Brigitte products

Automatically search Bijou Brigitte products on bijou-brigitte.com. Search the jewellery and accessories shop Bijou Brigitte by words or article number, one page of 48 products at a time: each product's article number, name, link, pictures, price, struck-through price, currency, labels (Sale, Online Exclusive) and materials. Optional: the shop's sort orders, a price range, and its filters (Material, Farbe, Kategorie, Ringgröße…), whose values filters gives. country picks the store: Germany by default, or Austria, Spain, France, Italy, the Netherlands or Poland, each with its own language and prices, so give the words in that store's language. An article number returns that one product, read from its page. A word that names a category (for example sale) returns the products of that category, and total_results is then null. items is empty when nothing matches and past the last page. A filter the page does not offer is refused, not ignored. The label "Trending", which the shop adds to some pictures after the page has loaded, is not in badges.

- Site: bijou-brigitte.com
- Address: `reduck/bijou-brigitte.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bijou-brigitte.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bijou-brigitte.com/search-products
```

## Input

- `query` (string, required): Search words, in the store's language, or an article number.
- `page` (integer, optional): Page of results, 48 products each.
- `sort` (string, optional): Sort order: nosto-recommendation (recommended, the default), neueste (newest), price-asc, price-desc, name-asc, name-desc.
- `limit` (integer, optional): Maximum number of products returned, from the 48 of a page.
- `country` (string, optional): Country code of the store to use, from the shop's country picker: DE (default), AT, ES, FR, IT, NL or PL. Each store has its own language, prices and delivery.
- `price_max` (number, optional): Maximum price, in the store's currency.
- `price_min` (number, optional): Minimum price, in the store's currency.
- `refinements` (array, optional): Filters as label:option, from filters of an earlier call, for example "Material:925 Silber". Options of one group are alternatives; different groups all apply. One the page does not offer is refused.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `filters` (array, required): The filters this page offers, before any is applied. A group with options goes in refinements as label:option; the price group gives its bounds.
- `ships_to` (string | null, required): The country of the store, as the page names it.
- `has_next_page` (boolean, required)
- `total_results` (integer | null, required): The count the page shows. Null when it shows none, as on a category page.

## FAQ

### What does "Search Bijou Brigitte products" do?

Search the jewellery and accessories shop Bijou Brigitte by words or article number, one page of 48 products at a time: each product's article number, name, link, pictures, price, struck-through price, currency, labels (Sale, Online Exclusive) and materials. Optional: the shop's sort orders, a price range, and its filters (Material, Farbe, Kategorie, Ringgröße…), whose values filters gives. country picks the store: Germany by default, or Austria, Spain, France, Italy, the Netherlands or Poland, each with its own language and prices, so give the words in that store's language. An article number returns that one product, read from its page. A word that names a category (for example sale) returns the products of that category, and total_results is then null. items is empty when nothing matches and past the last page. A filter the page does not offer is refused, not ignored. The label "Trending", which the shop adds to some pictures after the page has loaded, is not in badges.

### How do I automatically search Bijou Brigitte products on bijou-brigitte.com?

Ask an AI agent connected to Reduck to run reduck/bijou-brigitte.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bijou-brigitte.com/search-products

### Is there a bijou-brigitte.com API to search Bijou Brigitte products?

You do not need one. "Search Bijou Brigitte products" drives the real bijou-brigitte.com pages in a browser, so it works whether or not bijou-brigitte.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, country, price_max, price_min, refinements.

### What does it return?

It returns url, page, items, query, filters, ships_to, has_next_page, total_results.

### Do I need to be logged in to bijou-brigitte.com?

No. It only uses pages of bijou-brigitte.com that are reachable without signing in.

### Does it change anything on bijou-brigitte.com, or only read data?

It only reads. It looks things up on bijou-brigitte.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bijou-brigitte.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bijou-brigitte.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bijou-brigitte.com/search-products
