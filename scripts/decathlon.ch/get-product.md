# Get Decathlon Switzerland product

Automatically get Decathlon Switzerland product on decathlon.ch. Get the details of a Decathlon Switzerland product, with the price of each size in Swiss francs.

- Site: decathlon.ch
- Address: `reduck/decathlon.ch/get-product`
- Updated: 2026-12-05 (v4)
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

- `url` (string, required): The product page link, without its query: the form this script takes.
- `name` (string | null, required): The product name, as the page writes it.
- `price` (number | null, required): The price the page shows first, in Swiss francs: that of the first size of the color the link opens (the price of each size is in variants). Null when no size has a price.
- `images` (array, required): Every picture of the color the link opens, main one first.
- `currency` (string | null, required): The currency of price, as a code: CHF. Null when price is null.
- `variants` (array, required): The sizes of the color the link opens, in the page's order.
- `brand` (string | null, optional)
- `color` (string | null, optional): The color the link opens.
- `rating` (number | null, optional)
- `model_id` (string | null, optional)
- `description` (string | null, optional)
- `other_colors` (array, optional)
- `review_count` (integer | null, optional)
- `item_group_id` (string | null, optional)

## FAQ

### What does "Get Decathlon Switzerland product" do?

Fetch one Decathlon Switzerland (decathlon.ch) product page from its link (as returned by Search Decathlon Switzerland products). Returns the name, brand, description, rating and review count, the color the link opens, the price the page shows first (that of the first size) in Swiss francs (CHF), every picture of that color, and the sizes of that color: each with its sku id (the id Add Decathlon Switzerland product to cart takes), offer id, price and struck-through list price, the seller (Decathlon or a marketplace seller), the condition and whether it can be bought. Also lists the other colors of the product with their link. A link that is not a decathlon.ch product page fails with an error that says so. Works on a cloud browser (region eu-central-1, no proxy) and in your own browser.

### How do I automatically get Decathlon Switzerland product on decathlon.ch?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/get-product

### Is there a decathlon.ch API to get Decathlon Switzerland product?

You do not need one. "Get Decathlon Switzerland product" drives the real decathlon.ch pages in a browser, so it works whether or not decathlon.ch offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, brand, color, price, images, rating, currency, model_id, variants, description, other_colors, review_count, item_group_id.

### Do I need to be logged in to decathlon.ch?

No. It only uses pages of decathlon.ch that are reachable without signing in.

### Does it change anything on decathlon.ch, or only read data?

It only reads. It looks things up on decathlon.ch and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/decathlon.ch/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/decathlon.ch/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/decathlon.ch/get-product
