# Search Marktplaats ads

Automatically search Marktplaats ads on marktplaats.nl. Search the classified ads of marktplaats.nl with the filters of its search page: free text, category and subcategory id, price range in euros, condition, pickup or shipping, offered since, Direct Kopen only, a postcode with a distance, and its sort (relevance, newest, oldest, price ascending or descending). Returns one page of up to 30 ads as items: id, link, title, description, price in euros and the kind of price (fixed, bidding from, bid, see description), condition, delivery (Ophalen, Verzenden), reserved flag, date as the page writes it, city, distance, seller name and id, category, the labelled attributes of the ad and its promotion, with the total, the page count and has_next_page. The paid "Topadvertenties" the page shows above the results come apart in top_ads. A search with no match returns an empty list. An ad that asks for bids or says "see description" has a null price.

- Site: marktplaats.nl
- Address: `reduck/marktplaats.nl/search-products`
- Updated: 2026-12-15 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/marktplaats.nl/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/marktplaats.nl/search-products
```

## Input

- `page` (integer, optional): Result page, 30 ads a page. has_next_page says when to stop.
- `sort` (string, optional): Sort order of the results.
- `query` (string, optional): Free-text search. Optional when a category is given.
- `delivery` (string, optional): Pickup (Ophalen) or shipping (Verzenden) only.
- `postcode` (string, optional): Dutch postcode to search around, for example 1012AB.
- `condition` (array, optional): Conditions to keep, as the site names them.
- `price_max` (number, optional): Maximum price in euros.
- `price_min` (number, optional): Minimum price in euros.
- `buy_it_now` (boolean, optional): Only ads that can be bought at once (Direct Kopen).
- `category_id` (integer, optional): Main category id (l1), for example 445 for Fietsen en Brommers, 820 for Telecommunicatie.
- `offered_since` (string, optional): Ads offered since today, yesterday, a week, or always.
- `subcategory_id` (integer, optional): Subcategory id (l2), for example 1953 for Mobiele telefoons | Apple iPhone.
- `distance_meters` (integer, optional): Distance from the postcode in meters, for example 10000. Needs postcode.

## Output

- `page` (integer, required)
- `items` (array, required)
- `currency` (string, required)
- `has_next_page` (boolean, required)
- `url` (string, optional)
- `query` (string | null, optional)
- `total` (integer | null, optional)
- `top_ads` (array, optional): The paid Topadvertenties the page shows with the results.
- `max_page` (integer | null, optional)

## FAQ

### What does "Search Marktplaats ads" do?

Search the classified ads of marktplaats.nl with the filters of its search page: free text, category and subcategory id, price range in euros, condition, pickup or shipping, offered since, Direct Kopen only, a postcode with a distance, and its sort (relevance, newest, oldest, price ascending or descending). Returns one page of up to 30 ads as items: id, link, title, description, price in euros and the kind of price (fixed, bidding from, bid, see description), condition, delivery (Ophalen, Verzenden), reserved flag, date as the page writes it, city, distance, seller name and id, category, the labelled attributes of the ad and its promotion, with the total, the page count and has_next_page. The paid "Topadvertenties" the page shows above the results come apart in top_ads. A search with no match returns an empty list. An ad that asks for bids or says "see description" has a null price.

### How do I automatically search Marktplaats ads on marktplaats.nl?

Ask an AI agent connected to Reduck to run reduck/marktplaats.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marktplaats.nl/search-products

### Is there a marktplaats.nl API to search Marktplaats ads?

You do not need one. "Search Marktplaats ads" drives the real marktplaats.nl pages in a browser, so it works whether or not marktplaats.nl offers an API for this.

### What information do I need to provide?

Optional: page, sort, query, delivery, postcode, condition, price_max, price_min, buy_it_now, category_id, offered_since, subcategory_id, distance_meters.

### What does it return?

It returns url, page, items, query, total, top_ads, currency, max_page, has_next_page.

### Do I need to be logged in to marktplaats.nl?

No. It only uses pages of marktplaats.nl that are reachable without signing in.

### Does it change anything on marktplaats.nl, or only read data?

It only reads. It looks things up on marktplaats.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/marktplaats.nl/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/marktplaats.nl/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/marktplaats.nl/search-products
