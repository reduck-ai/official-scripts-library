# Search Chrono24 watches

Automatically search Chrono24 watches on chrono24.com. Search the watch listings of Chrono24 (chrono24.com, prices for the United States) by free text: a brand, a model, a reference number or a listing code. Returns one page of up to 60 listings, promoted ones included, with has_next_page. Each listing gives its id, link, name (the model, then the seller's own title), price, pictures, delivery line, shipping price, badges such as Popular or Promoted, whether the seller is private, and where the seller is. Optional: the site's sort orders, new or used, a price range, watches that can be certified by Chrono24, watches in stock, brands, models and the seller's country. filters gives the quick filters the site offers for this search, with the ids of brands and models. country sets the delivery country, which changes prices and shipping; ships_to is the country the site then delivers to. A result shows no condition and no rating: Get Chrono24 watch gives them. A listing code opens its watch: items then holds that one watch, with its condition and its seller's rating. When nothing matches, items is empty and message gives the site's words. A page past the last one is refused.

- Site: chrono24.com
- Address: `reduck/chrono24.com/search-products`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chrono24.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chrono24.com/search-products
```

## Input

- `query` (string, required): Free-text search: a brand, a model, a reference number (124060) or a listing code.
- `page` (integer, optional): Result page, 60 listings a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the site. Default: relevance.
- `country` (string, optional): Delivery country, as a code of the site's Shipping to list (FR). Default US.
- `in_stock` (boolean, optional): true keeps the watches that the site's Item is in stock filter keeps.
- `brand_ids` (array, optional): Brands, by the number of a manufacturerIds value in filters (221 is Rolex).
- `certified` (boolean, optional): true keeps the watches that the site's Certified filter keeps.
- `condition` (string, optional): new (New/Unworn) or used. Default: both.
- `model_ids` (array, optional): Models, by the number of a models value in filters (1 is Submariner).
- `price_max` (integer, optional): Maximum price, in US dollars.
- `price_min` (integer, optional): Minimum price, in US dollars.
- `seller_countries` (array, optional): Countries the seller is in, as codes (US).

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `query` (string, required)
- `message` (string | null, required): What the site says when nothing matches.
- `ships_to` (string | null, required): The delivery country selected on the site.
- `has_next_page` (boolean, required)
- `sort` (string | null, optional)
- `filters` (array, optional): The quick filters offered for this search.
- `heading` (string | null, optional)
- `total_text` (string | null, optional): The number of listings, in the page's words.

## FAQ

### What does "Search Chrono24 watches" do?

Search the watch listings of Chrono24 (chrono24.com, prices for the United States) by free text: a brand, a model, a reference number or a listing code. Returns one page of up to 60 listings, promoted ones included, with has_next_page. Each listing gives its id, link, name (the model, then the seller's own title), price, pictures, delivery line, shipping price, badges such as Popular or Promoted, whether the seller is private, and where the seller is. Optional: the site's sort orders, new or used, a price range, watches that can be certified by Chrono24, watches in stock, brands, models and the seller's country. filters gives the quick filters the site offers for this search, with the ids of brands and models. country sets the delivery country, which changes prices and shipping; ships_to is the country the site then delivers to. A result shows no condition and no rating: Get Chrono24 watch gives them. A listing code opens its watch: items then holds that one watch, with its condition and its seller's rating. When nothing matches, items is empty and message gives the site's words. A page past the last one is refused.

### How do I automatically search Chrono24 watches on chrono24.com?

Ask an AI agent connected to Reduck to run reduck/chrono24.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chrono24.com/search-products

### Is there a chrono24.com API to search Chrono24 watches?

You do not need one. "Search Chrono24 watches" drives the real chrono24.com pages in a browser, so it works whether or not chrono24.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, country, in_stock, brand_ids, certified, condition, model_ids, price_max, price_min, seller_countries.

### What does it return?

It returns url, page, sort, items, query, filters, heading, message, ships_to, total_text, has_next_page.

### Do I need to be logged in to chrono24.com?

No. It only uses pages of chrono24.com that are reachable without signing in.

### Does it change anything on chrono24.com, or only read data?

It only reads. It looks things up on chrono24.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chrono24.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chrono24.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chrono24.com/search-products
