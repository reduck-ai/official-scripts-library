# Search Grubhub restaurants

Automatically search Grubhub restaurants on grubhub.com. Search Grubhub for the restaurants and stores that deliver a dish, a cuisine or a name to a US ZIP code or address, with the site's sort orders and filters. Returns one page of up to 36 stores as the results page lists them: name, link, picture, delivery time (or Closed), rating and rating count, cuisines, distance, address, delivery fee line, order minimum, offers ("$10 off $50+") and the matching dishes of its menu with their prices. A store has no single price, so price is null: menu_items and Get Grubhub restaurant and menu give the dish prices. ships_to is the delivery place as the page names it. Without zipCode or address, it searches New York 10001. A search with no match, a place with nothing open, or a page past the last one returns an empty list. A place outside the United States is refused.

- Site: grubhub.com
- Address: `reduck/grubhub.com/search-products`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/grubhub.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/grubhub.com/search-products
```

## Input

- `query` (string, required): What to search, as typed in the search box: a dish, a cuisine or a restaurant (pizza, ramen, Five Guys).
- `page` (integer, optional): The page of results, from 1.
- `sort` (string, optional): The order of the results: default (Recommended), distance, delivery_estimate (Fastest), avg_rating (Rating), price (low to high) or price_desc (high to low).
- `limit` (integer, optional): The most stores to return from the page.
- `address` (string, optional): A full US address to deliver to (350 5th Ave, New York, NY 10118), for the exact stores and times of that address. Not used when zipCode is given.
- `dietary` (string, optional): The Dietary filter.
- `zipCode` (string, optional): The US ZIP code to deliver to (94103). Default: 10001, New York.
- `open_now` (boolean, optional): Only stores open now (the Open Now filter).
- `offers_only` (boolean, optional): Only stores with an offer (the Offers filter).
- `grubhub_plus` (boolean, optional): Only stores of the Grubhub+ membership.
- `four_stars_and_up` (boolean, optional): Only stores rated 4 stars and up.
- `thirty_minutes_or_less` (boolean, optional): Only stores that deliver in 30 minutes or less.

## Output

- `items` (array, required)
- `ships_to` (string, required)
- `page` (integer, optional)
- `query` (string, optional)
- `has_next_page` (boolean, optional)
- `total_results` (integer | null, optional)
- `suggested_query` (string | null, optional): The spelling Grubhub proposes instead of the query.

## FAQ

### What does "Search Grubhub restaurants" do?

Search Grubhub for the restaurants and stores that deliver a dish, a cuisine or a name to a US ZIP code or address, with the site's sort orders and filters. Returns one page of up to 36 stores as the results page lists them: name, link, picture, delivery time (or Closed), rating and rating count, cuisines, distance, address, delivery fee line, order minimum, offers ("$10 off $50+") and the matching dishes of its menu with their prices. A store has no single price, so price is null: menu_items and Get Grubhub restaurant and menu give the dish prices. ships_to is the delivery place as the page names it. Without zipCode or address, it searches New York 10001. A search with no match, a place with nothing open, or a page past the last one returns an empty list. A place outside the United States is refused.

### How do I automatically search Grubhub restaurants on grubhub.com?

Ask an AI agent connected to Reduck to run reduck/grubhub.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grubhub.com/search-products

### Is there a grubhub.com API to search Grubhub restaurants?

You do not need one. "Search Grubhub restaurants" drives the real grubhub.com pages in a browser, so it works whether or not grubhub.com offers an API for this.

### What information do I need to provide?

Required: query. Optional: page, sort, limit, address, dietary, zipCode, open_now, offers_only, grubhub_plus, four_stars_and_up, thirty_minutes_or_less.

### What does it return?

It returns page, items, query, ships_to, has_next_page, total_results, suggested_query.

### Do I need to be logged in to grubhub.com?

No. It only uses pages of grubhub.com that are reachable without signing in.

### Does it change anything on grubhub.com, or only read data?

It only reads. It looks things up on grubhub.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/grubhub.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/grubhub.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/grubhub.com/search-products
