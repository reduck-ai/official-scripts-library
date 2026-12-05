# Get Darty product offers

Automatically get Darty product offers on darty.com. List every offer for a Darty.com product: Darty's own and each marketplace seller's.

- Site: darty.com
- Address: `reduck/darty.com/get-product-offers`
- Updated: 2026-12-02 (v3)
- Author: Reduck AI (reduck)

## About

Use it to compare sellers before you buy. For each offer you get the seller, its rating, the condition, price and earlier price in euros, and the delivery promise. Give the offer id to the Darty add to cart script to buy from that seller. A product with no offer left gives an empty list. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/darty.com/get-product-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/darty.com/get-product-offers
```

## Input

- `product` (string, required): The Darty product id (e.g. 8194050, as Search Darty products returns it) or its darty.com product link.

## Output

- `offers` (array, required)
- `product_id` (string, required)
- `url` (string, optional)
- `offer_count` (integer, optional)

## FAQ

### What does "Get Darty product offers" do?

List every offer for one Darty.com (France) product from its id or link, as the product's offers page shows them: Darty's own offer and each marketplace seller's, with the offer id (none for Darty's own), the cart code, seller, seller id, rating and origin, condition, price and struck-through price in euros, and the delivery promise. Pass offer_id to Add a product to the Darty cart to buy from that seller. A product with no offer left gives an empty list; an id Darty does not know fails with an error that says so. Works in a cloud browser and in your own browser. On a managed browser, DataDome often blocks this site, at once or after its slider check. Use your own browser (a paired device) for reliable runs.

### How do I automatically get Darty product offers on darty.com?

Ask an AI agent connected to Reduck to run reduck/darty.com/get-product-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/get-product-offers

### Is there a darty.com API to get Darty product offers?

You do not need one. "Get Darty product offers" drives the real darty.com pages in a browser, so it works whether or not darty.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, offers, product_id, offer_count.

### Do I need to be logged in to darty.com?

No. It only uses pages of darty.com that are reachable without signing in.

### Does it change anything on darty.com, or only read data?

It only reads. It looks things up on darty.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/darty.com/get-product-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/darty.com/get-product-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/darty.com/get-product-offers
