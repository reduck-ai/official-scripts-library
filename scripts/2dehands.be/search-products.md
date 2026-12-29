# Search 2dehands ads

Automatically search 2dehands ads on 2dehands.be. Search the classified ads of 2dehands.be with the filters of its search page: free text, category and subcategory id, price range in euros, condition, pickup or shipping, offered since, ad language, the filters of a category (such as fuel or simlock), a Belgian postcode with a distance, and its sort (relevance, newest, oldest, price ascending or descending). Returns one page of up to 30 ads as items: id, link, title, description, price in euros and the kind of price (fixed, bidding from, bid, see description, free), the discount code the seller gives in the text (coupon), pictures, condition, pickup or shipping, reserved flag, date as the page writes it, city, distance, seller name and id, category and the labelled attributes of the ad, with the total, the page count and has_next_page. The paid Topadvertenties shown above the results come apart in top_ads, and available_filters lists the filters this search offers. A search with no match returns an empty list. An ad that asks for bids or says "see description" has a null price; a free ad has price 0. The shipping price is only on the page of the ad (Get a 2dehands ad).

- Site: 2dehands.be
- Address: `reduck/2dehands.be/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/2dehands.be/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/2dehands.be/search-products
```

## Input

- `page` (integer, optional): Result page, 30 ads a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the results.
- `query` (string, optional): Free-text search. Optional when category_id is given.
- `filters` (array, optional): Other filters of the search, each as key:value taken from available_filters, for example simlock:Zonder simlock. A value the search does not offer is refused.
- `zipCode` (string, optional): Belgian postcode the shopper is at, for example 9000: each ad then gives its distance from it.
- `delivery` (string, optional): Pickup (Ophalen) or shipping (Verzenden) only.
- `language` (string, optional): Only the ads written in Dutch or in French. Both without it.
- `condition` (array, optional): Conditions to keep, as the site names them.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.
- `category_id` (integer, optional): Main category id, for example 445 for Fietsen en Brommers, 820 for Telecommunicatie, 91 for Auto's.
- `offered_since` (string, optional): Ads offered since today, yesterday, a week, or always.
- `subcategory_id` (integer, optional): Subcategory id, for example 1953 for Mobiele telefoons | Apple iPhone. Needs category_id.
- `distance_meters` (integer, optional): Keep the ads within this distance of zipCode, in meters, for example 10000. Needs zipCode.

## Output

- `page` (integer, required)
- `items` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `url` (string | null, optional)
- `query` (string | null, optional)
- `total` (integer | null, optional)
- `top_ads` (array, optional): The paid Topadvertenties the page shows above the results.
- `max_page` (integer | null, optional)
- `ships_to` (string | null, optional)
- `available_filters` (array, optional)

## FAQ

### What does "Search 2dehands ads" do?

Search the classified ads of 2dehands.be with the filters of its search page: free text, category and subcategory id, price range in euros, condition, pickup or shipping, offered since, ad language, the filters of a category (such as fuel or simlock), a Belgian postcode with a distance, and its sort (relevance, newest, oldest, price ascending or descending). Returns one page of up to 30 ads as items: id, link, title, description, price in euros and the kind of price (fixed, bidding from, bid, see description, free), the discount code the seller gives in the text (coupon), pictures, condition, pickup or shipping, reserved flag, date as the page writes it, city, distance, seller name and id, category and the labelled attributes of the ad, with the total, the page count and has_next_page. The paid Topadvertenties shown above the results come apart in top_ads, and available_filters lists the filters this search offers. A search with no match returns an empty list. An ad that asks for bids or says "see description" has a null price; a free ad has price 0. The shipping price is only on the page of the ad (Get a 2dehands ad).

### How do I automatically search 2dehands ads on 2dehands.be?

Ask an AI agent connected to Reduck to run reduck/2dehands.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/2dehands.be/search-products

### Is there a 2dehands.be API to search 2dehands ads?

You do not need one. "Search 2dehands ads" drives the real 2dehands.be pages in a browser, so it works whether or not 2dehands.be offers an API for this.

### What information do I need to provide?

Optional: page, sort, query, filters, zipCode, delivery, language, condition, price_max, price_min, category_id, offered_since, subcategory_id, distance_meters.

### What does it return?

It returns url, page, items, query, total, top_ads, currency, max_page, ships_to, has_next_page, available_filters.

### Do I need to be logged in to 2dehands.be?

No. It only uses pages of 2dehands.be that are reachable without signing in.

### Does it change anything on 2dehands.be, or only read data?

It only reads. It looks things up on 2dehands.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/2dehands.be/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/2dehands.be/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/2dehands.be/search-products
