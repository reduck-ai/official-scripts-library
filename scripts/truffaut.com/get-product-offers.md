# Get Truffaut product offers

Automatically get Truffaut product offers on truffaut.com. See every offer for one Truffaut product, from Truffaut and the marketplace sellers, with prices in euros and delivery.

- Site: truffaut.com
- Address: `reduck/truffaut.com/get-product-offers`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Use it to compare sellers before you buy. For each offer you get the seller, the price and former price, shipping, the earliest delivery date, the seller's reviews and the most units you can add. Pass an offer id to the Add Truffaut product to cart script. Shipping and delivery texts are in French. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/truffaut.com/get-product-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/truffaut.com/get-product-offers
```

## Input

- `product` (string, required): Product id from Search Truffaut products (for example 2063193), or a product page link.

## Output

- `name` (string | null, required)
- `offers` (array, required)
- `productId` (string, required)

## FAQ

### What does "Get Truffaut product offers" do?

List every offer for one product of the Truffaut French store (truffaut.com), the marketplace: the first offer the product page puts forward, then the other sellers' offers in the site's order. For each offer: offer id (null for the offer Truffaut sells itself), seller and seller page link, price and former price in euros (taxes included), shipping and earliest delivery date as the site writes them in French, the seller's share of positive reviews and review count, and the most units the site lets you add. Takes a product id or product page link from Search Truffaut products; one the site does not know fails with an error that says so. Pass an offer id to Add Truffaut product to cart.

### How do I automatically get Truffaut product offers on truffaut.com?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/get-product-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/get-product-offers

### Is there a truffaut.com API to get Truffaut product offers?

You do not need one. "Get Truffaut product offers" drives the real truffaut.com pages in a browser, so it works whether or not truffaut.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns name, offers, productId.

### Do I need to be logged in to truffaut.com?

No. It only uses pages of truffaut.com that are reachable without signing in.

### Does it change anything on truffaut.com, or only read data?

It only reads. It looks things up on truffaut.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/get-product-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/get-product-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/truffaut.com/get-product-offers
