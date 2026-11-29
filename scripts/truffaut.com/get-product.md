# Get Truffaut product

Automatically get Truffaut product on truffaut.com. Read one product of the Truffaut French store (truffaut.com) from its product id or its product page link: reference, name, link, price and former price in euros (taxes included) of the first offer, eco-participation, online availability, color, category, images, description text, the number of offers and the first offer the page puts forward (Truffaut or a marketplace seller, with its offer id, shipping and delivery date). Stock and price are what a new guest sees online, with no store chosen. A product id or link that the site does not know fails with an error that says so. Get Truffaut product offers lists every seller's offer.

- Site: truffaut.com
- Address: `reduck/truffaut.com/get-product`
- Updated: 2026-11-27 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/truffaut.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/truffaut.com/get-product
```

## Input

- `product` (string, required): Product id from Search Truffaut products (for example 4278064), or a product page link such as https://www.truffaut.com/terreau-universel-jardin-france-20l-1115061.html.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `color` (string | null, required)
- `price` (number | null, required): Price of the first offer in euros, taxes included.
- `buyBox` (object, required)
- `images` (array, required)
- `category` (string | null, required)
- `currency` (string, required)
- `productId` (string, required)
- `reference` (string | null, required)
- `offerCount` (integer, required): Number of offers on the page; Get Truffaut product offers lists them.
- `description` (string | null, required)
- `formerPrice` (number | null, required)
- `availability` (string | null, required): Online availability as the site states it, for example InStock.
- `ecoParticipation` (number | null, required): Eco-participation in euros, included in the price.

## FAQ

### What does "Get Truffaut product" do?

Read one product of the Truffaut French store (truffaut.com) from its product id or its product page link: reference, name, link, price and former price in euros (taxes included) of the first offer, eco-participation, online availability, color, category, images, description text, the number of offers and the first offer the page puts forward (Truffaut or a marketplace seller, with its offer id, shipping and delivery date). Stock and price are what a new guest sees online, with no store chosen. A product id or link that the site does not know fails with an error that says so. Get Truffaut product offers lists every seller's offer.

### How do I automatically get Truffaut product on truffaut.com?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/get-product

### Is there a truffaut.com API to get Truffaut product?

You do not need one. "Get Truffaut product" drives the real truffaut.com pages in a browser, so it works whether or not truffaut.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, color, price, buyBox, images, category, currency, productId, reference, offerCount, description, formerPrice, availability, ecoParticipation.

### Do I need to be logged in to truffaut.com?

No. It only uses pages of truffaut.com that are reachable without signing in.

### Does it change anything on truffaut.com, or only read data?

It only reads. It looks things up on truffaut.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/truffaut.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/truffaut.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/truffaut.com/get-product
