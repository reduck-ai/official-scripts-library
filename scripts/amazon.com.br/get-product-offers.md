# Get Amazon.com.br product offers from all sellers

Automatically get Amazon.com.br product offers from all sellers on amazon.com.br. List every seller that offers an Amazon.com.br product, with price, condition, rating and delivery estimate.

- Site: amazon.com.br
- Address: `reduck/amazon.com.br/get-product-offers`
- Updated: 2026-12-14 (v3)
- Author: Reduck AI (reduck)

## About

Use it to compare sellers before you buy. It gives 10 offers a page, and page 1 also shows the buy-box offer. Prices are for a Brazilian postcode. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/amazon.com.br/get-product-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/amazon.com.br/get-product-offers
```

## Input

- `asin` (string, required): Amazon ASIN, as in /dp/<ASIN>.
- `page` (integer, optional): Page of the offer list, 10 offers each.
- `zipCode` (string, optional): Brazilian postcode used to pin the store location.

## Output

- `url` (string, required)
- `asin` (string, required)
- `page` (integer, required)
- `offers` (array, required)
- `total_offers` (integer | null, required): Offers Amazon counts for the product; null when the page does not show the count.
- `has_next_page` (boolean, required)
- `zip` (string, optional)
- `title` (string | null, optional)

## FAQ

### What does "Get Amazon.com.br product offers from all sellers" do?

List every seller offering an Amazon.com.br product, one page of 10 offers at a time: price as a number with its currency code and the page's text, condition, seller name and id, seller rating, ships-from and delivery estimate. Page 1 also carries the buy-box offer. Prices are pinned to a Brazilian postcode. A browser that Amazon refuses with its "Access restricted" page fails with cause "blocked": run it again from another browser.

### How do I automatically get Amazon.com.br product offers from all sellers on amazon.com.br?

Ask an AI agent connected to Reduck to run reduck/amazon.com.br/get-product-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.br/get-product-offers

### Is there a amazon.com.br API to get Amazon.com.br product offers from all sellers?

You do not need one. "Get Amazon.com.br product offers from all sellers" drives the real amazon.com.br pages in a browser, so it works whether or not amazon.com.br offers an API for this.

### What information do I need to provide?

Required: asin. Optional: page, zipCode.

### What does it return?

It returns url, zip, asin, page, title, offers, total_offers, has_next_page.

### Do I need to be logged in to amazon.com.br?

No. It only uses pages of amazon.com.br that are reachable without signing in.

### Does it change anything on amazon.com.br, or only read data?

It only reads. It looks things up on amazon.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/amazon.com.br/get-product-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/amazon.com.br/get-product-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/amazon.com.br/get-product-offers
