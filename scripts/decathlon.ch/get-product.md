# Get Decathlon Switzerland product

Automatically get Decathlon Switzerland product on decathlon.ch. Get the details of a Decathlon Switzerland product, with the price of each size in Swiss francs.

- Site: decathlon.ch
- Address: `reduck/decathlon.ch/get-product`
- Updated: 2026-12-02 (v2)
- Author: Reduck AI (reduck)

## About

Give it a product link, for example from the search script. You get the title, brand, description, rating, images, the other colors, and for each size its id, price, seller and whether you can buy it. Use the size's id to add it to the cart. It works in your own browser through the Reduck extension, not in a cloud browser. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/decathlon.ch/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/get-product
```

## Input

- `url` (string, required): Link of the product page (https://www.decathlon.ch/fr/p/...), as returned by Search Decathlon Switzerland products.

## Output

- `url` (string, required)
- `title` (string | null, required)
- `variants` (array, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string, optional)
- `model_id` (string | null, optional)
- `description` (string | null, optional)
- `other_colors` (array, optional)
- `review_count` (integer | null, optional)
- `item_group_id` (string | null, optional)

## FAQ

### What does "Get Decathlon Switzerland product" do?

Fetch one Decathlon Switzerland (decathlon.ch) product page from its link (as returned by Search Decathlon Switzerland products). Returns the title, brand, description, rating and review count, the color shown, the images, and the variants of that color: each size with its sku id (the id Add Decathlon Switzerland product to cart takes), offer id, price and struck-through list price in Swiss francs, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. Each size has one offer, so there is no offers script. A link that is not a decathlon.ch product page fails with an error that says so. Works in your own browser (the extension), not in a cloud browser.

### How do I automatically get Decathlon Switzerland product on decathlon.ch?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/get-product

### Is there a decathlon.ch API to get Decathlon Switzerland product?

You do not need one. "Get Decathlon Switzerland product" drives the real decathlon.ch pages in a browser, so it works whether or not decathlon.ch offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, brand, color, title, images, rating, currency, model_id, variants, description, other_colors, review_count, item_group_id.

### Do I need to be logged in to decathlon.ch?

No. It only uses pages of decathlon.ch that are reachable without signing in.

### Does it change anything on decathlon.ch, or only read data?

It only reads. It looks things up on decathlon.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ch/get-product
