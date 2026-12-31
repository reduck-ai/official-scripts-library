# Search BYD Australia vehicles

Automatically search BYD Australia vehicles on bydautomotive.com.au. List the new BYD cars, SUVs and utes sold in Australia on bydautomotive.com.au: every variant of one model (query: shark 6, seal, sealion 7), of one powertrain, the filter of the site's Build & Price page, or of the whole range. The site has no text search: query is a model by the name in its address, not a variant or a kind of car. Any other text (shark 6 performance, electric suv) fails with the cause unknown_model and the names of the models: retry with one of them, or leave query out for the whole range. Returns one item per variant, as each has its own price: id, link, name, model, tagline, powertrain, body type, seats, transmission and picture. price is the Drive Away Price of the site for private registration in the state of ships_to: the vehicle with its default options and the on-road fees (stamp duty, registration, CTP, dealer delivery fee), which on_road_fees lists. vehicle_price is the price before these fees. zipCode, an Australian postcode, sets the state; without it, the site's default state. An unknown postcode fails with the cause bad_postcode. coupon is the running offer with its dates, such as a cashback paid after delivery: price does not include it. The list shows no stock, rating or struck-out price: these fields are null, and get-product gives the stock near a postcode. A model that does not have the powertrain asked for returns an empty list.

- Site: bydautomotive.com.au
- Address: `reduck/bydautomotive.com.au/search-products`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bydautomotive.com.au/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bydautomotive.com.au/search-products
```

## Input

- `limit` (integer, optional): The most vehicles to return.
- `query` (string, optional): One model, by the name in the address of its page: shark 6, seal, sealion 7, atto 3 evo, atto 2 dmi. Leave it out for the whole range.
- `zipCode` (string, optional): An Australian postcode, such as 3000: it sets the state of the on-road fees.
- `powertrain` (string, optional): The filter of the Build & Price page, for the whole range.

## Output

- `items` (array, required)
- `currency` (string, required)
- `total_results` (integer, required)
- `query` (string | null, optional)
- `ships_to` (string | null, optional)

## FAQ

### What does "Search BYD Australia vehicles" do?

List the new BYD cars, SUVs and utes sold in Australia on bydautomotive.com.au: every variant of one model (query: shark 6, seal, sealion 7), of one powertrain, the filter of the site's Build & Price page, or of the whole range. The site has no text search: query is a model by the name in its address, not a variant or a kind of car. Any other text (shark 6 performance, electric suv) fails with the cause unknown_model and the names of the models: retry with one of them, or leave query out for the whole range. Returns one item per variant, as each has its own price: id, link, name, model, tagline, powertrain, body type, seats, transmission and picture. price is the Drive Away Price of the site for private registration in the state of ships_to: the vehicle with its default options and the on-road fees (stamp duty, registration, CTP, dealer delivery fee), which on_road_fees lists. vehicle_price is the price before these fees. zipCode, an Australian postcode, sets the state; without it, the site's default state. An unknown postcode fails with the cause bad_postcode. coupon is the running offer with its dates, such as a cashback paid after delivery: price does not include it. The list shows no stock, rating or struck-out price: these fields are null, and get-product gives the stock near a postcode. A model that does not have the powertrain asked for returns an empty list.

### How do I automatically search BYD Australia vehicles on bydautomotive.com.au?

Ask an AI agent connected to Reduck to run reduck/bydautomotive.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bydautomotive.com.au/search-products

### Is there a bydautomotive.com.au API to search BYD Australia vehicles?

You do not need one. "Search BYD Australia vehicles" drives the real bydautomotive.com.au pages in a browser, so it works whether or not bydautomotive.com.au offers an API for this.

### What information do I need to provide?

Optional: limit, query, zipCode, powertrain.

### What does it return?

It returns items, query, currency, ships_to, total_results.

### Do I need to be logged in to bydautomotive.com.au?

No. It only uses pages of bydautomotive.com.au that are reachable without signing in.

### Does it change anything on bydautomotive.com.au, or only read data?

It only reads. It looks things up on bydautomotive.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bydautomotive.com.au/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bydautomotive.com.au/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bydautomotive.com.au/search-products
