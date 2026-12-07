# Get idealo.de price history

Automatically get idealo.de price history on idealo.de. Get the daily lowest price of an idealo.de product over 1 month to 1 year, with the average, lowest and highest price.

- Site: idealo.de
- Address: `reduck/idealo.de/get-price-history`
- Updated: 2026-12-05 (v2)
- Author: Reduck AI (reduck)

## About

Use it to see if a price is really low before you buy. Give the product's idealo id, from a search or from the product link. It also gives the current lowest price, the number of offers and, when idealo marks a bargain, the saving. A product with no recorded price gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/idealo.de/get-price-history`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/idealo.de/get-price-history
```

## Input

- `product_id` (string, required): idealo product id: the product_id of search-products or get-deals, or the number in a product page link.
- `period` (string, optional): Period of the chart, as the site offers it: 1 month, 3 months (the default), 6 months or 1 year.

## Output

- `url` (string, required)
- `site` (string, required)
- `title` (string | null, required)
- `period` (string, required)
- `points` (array, required): The lowest price of each day, oldest first. Days with no offer are left out. Empty when idealo has no price history for the product.
- `bargain` (object | null, required): When the site marks the product as a bargain: the price now, the lowest average price of the last 90 days it compares with, and the saving. Null otherwise.
- `product_id` (string, required)
- `statistics` (object | null, required): The figures the chart shows for the period. Null with no history.
- `currency` (string | null, optional)
- `offer_count` (integer | null, optional)
- `lowest_price_now` (number | null, optional): Lowest offer on the product page now.

## FAQ

### What does "Get idealo.de price history" do?

Get the price history idealo.de shows for one product, by its idealo product id (from search-offers, get-deals, or the number in a product page link). Returns the product title, the lowest price on the page now and the number of offers, and for the period you choose (1 month, 3 months, 6 months or 1 year) the lowest price of each day, oldest first, with the figures the chart shows: average, lowest and highest price, and how many days ago the lowest and highest were. When the site marks the product as a bargain, the answer also gives the price it compares with and the saving. A product with no recorded price returns an empty list. An unknown product id fails with a message that says so, and so does a run that the site does not send its chart to.

### How do I automatically get idealo.de price history on idealo.de?

Ask an AI agent connected to Reduck to run reduck/idealo.de/get-price-history, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/idealo.de/get-price-history

### Is there a idealo.de API to get idealo.de price history?

You do not need one. "Get idealo.de price history" drives the real idealo.de pages in a browser, so it works whether or not idealo.de offers an API for this.

### What information do I need to provide?

Required: product_id. Optional: period.

### What does it return?

It returns url, site, title, period, points, bargain, currency, product_id, statistics, offer_count, lowest_price_now.

### Do I need to be logged in to idealo.de?

No. It only uses pages of idealo.de that are reachable without signing in.

### Does it change anything on idealo.de, or only read data?

It only reads. It looks things up on idealo.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/idealo.de/get-price-history, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/idealo.de/get-price-history

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/idealo.de/get-price-history
