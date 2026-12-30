# Browse Boost Mobile phones and devices

Automatically browse Boost Mobile phones and devices on boostmobile.com. List the products of Boost Mobile's shop with the filters it offers, 12 a page: each product's name, brand, URL, picture, price, coupon, condition (Renewed for used phones), delivery label and badges. price is what the device costs alone. The lower price that Boost advertises (offer_price) asks for something, such as a plan, months paid ahead or a number brought to Boost: coupon gives each offer with its terms. Boost has no text search: products are found by category (phones, tablets, watches) and filters given as group:value, such as manufacturer:apple, os-type:android or deals:free-phones. A phone filter the shop does not know fails with an error. The cards show no rating, delivery price or place, so these are null. Results come in the shop's featured order. Returns total_results and has_next_page; pass page for the next page. An empty list means the shop has no match.

- Site: boostmobile.com
- Address: `reduck/boostmobile.com/search-products`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boostmobile.com/search-products`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/search-products
```

## Input

- `page` (integer, optional): Result page, 12 a page. has_next_page says when to stop.
- `filters` (array, optional): Filters as group:value, as the shop names them: manufacturer:apple|boost|motorola|samsung|google, os-type:ios|android, deals:top-deals|free-phones|pay-with-affirm|newly-released|renewed, delivery-methods:store-to-door.
- `category` (string, optional): handsets (phones), tablets or watches.

## Output

- `url` (string, required)
- `page` (integer, required)
- `items` (array, required)
- `has_next_page` (boolean, required)
- `currency` (string, optional)
- `total_results` (integer | null, optional)

## FAQ

### What does "Browse Boost Mobile phones and devices" do?

List the products of Boost Mobile's shop with the filters it offers, 12 a page: each product's name, brand, URL, picture, price, coupon, condition (Renewed for used phones), delivery label and badges. price is what the device costs alone. The lower price that Boost advertises (offer_price) asks for something, such as a plan, months paid ahead or a number brought to Boost: coupon gives each offer with its terms. Boost has no text search: products are found by category (phones, tablets, watches) and filters given as group:value, such as manufacturer:apple, os-type:android or deals:free-phones. A phone filter the shop does not know fails with an error. The cards show no rating, delivery price or place, so these are null. Results come in the shop's featured order. Returns total_results and has_next_page; pass page for the next page. An empty list means the shop has no match.

### How do I automatically browse Boost Mobile phones and devices on boostmobile.com?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/search-products

### Is there a boostmobile.com API to browse Boost Mobile phones and devices?

You do not need one. "Browse Boost Mobile phones and devices" drives the real boostmobile.com pages in a browser, so it works whether or not boostmobile.com offers an API for this.

### What information do I need to provide?

Optional: page, filters, category.

### What does it return?

It returns url, page, items, currency, has_next_page, total_results.

### Do I need to be logged in to boostmobile.com?

No. It only uses pages of boostmobile.com that are reachable without signing in.

### Does it change anything on boostmobile.com, or only read data?

It only reads. It looks things up on boostmobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/search-products, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/search-products

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boostmobile.com/search-products
