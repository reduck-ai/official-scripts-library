# Get Zalando product offers

Automatically get Zalando product offers on zalando.fr. List every offer for one product of the Zalando France store (zalando.fr): Zalando is a marketplace, so one size can be sold by Zalando and by partner sellers. For each size and each seller, returns the size id (offerId), the size, the seller name and id, the price and original price in euros, the stock level, whether it is available, who ships it, and whether it is the offer the site shows first. Pass the seller id to Add a product to the Zalando cart to buy from that seller. A product id that the store does not have fails with a message that says so.

- Site: zalando.fr
- Address: `reduck/zalando.fr/get-product-offers`
- Updated: 2026-11-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/zalando.fr/get-product-offers`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/zalando.fr/get-product-offers
```

## Input

- `product` (string, required): The Zalando product id (such as VE121C21O-O11, from Search Zalando products) or a zalando.fr product link.

## Output

- `name` (string | null, required)
- `brand` (string | null, required)
- `offers` (array, required)
- `currency` (string | null, required): The currency of the prices, as the site gives it.
- `productId` (string, required)

## FAQ

### What does "Get Zalando product offers" do?

List every offer for one product of the Zalando France store (zalando.fr): Zalando is a marketplace, so one size can be sold by Zalando and by partner sellers. For each size and each seller, returns the size id (offerId), the size, the seller name and id, the price and original price in euros, the stock level, whether it is available, who ships it, and whether it is the offer the site shows first. Pass the seller id to Add a product to the Zalando cart to buy from that seller. A product id that the store does not have fails with a message that says so.

### How do I automatically get Zalando product offers on zalando.fr?

Ask an AI agent connected to Reduck to run reduck/zalando.fr/get-product-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.fr/get-product-offers

### Is there a zalando.fr API to get Zalando product offers?

You do not need one. "Get Zalando product offers" drives the real zalando.fr pages in a browser, so it works whether or not zalando.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns name, brand, offers, currency, productId.

### Do I need to be logged in to zalando.fr?

No. It only uses pages of zalando.fr that are reachable without signing in.

### Does it change anything on zalando.fr, or only read data?

It only reads. It looks things up on zalando.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/zalando.fr/get-product-offers, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.fr/get-product-offers

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/zalando.fr/get-product-offers
