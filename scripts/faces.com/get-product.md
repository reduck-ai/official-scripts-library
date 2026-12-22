# Get a FACES product

Automatically get a FACES product on faces.com. Read one product of the FACES beauty store (faces.com, which serves the UAE store faces.ae, prices in AED) from its page link or its product id (as Search FACES products returns them). Returns its brand, name, type, the selected size or shade, price, struck-through price, badges, each size or shade with its price, discount and stock, the delivery and pickup lines the page shows, the description, pictures, and the rating and review count when the page shows them. A product that no longer exists fails with a not found error.

- Site: faces.com
- Address: `reduck/faces.com/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/faces.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/faces.com/get-product
```

## Input

- `id` (string, optional): The product id, as Search FACES products returns it (e.g. pm009117422119). Used when no url is given.
- `url` (string, optional): The product page link, as Search FACES products returns it, e.g. https://www.faces.ae/en/p/dior-sauvage-elixir-pm009117422119.html.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `pickup` (string | null, optional)
- `options` (array, optional)
- `in_stock` (boolean | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `variant_id` (string | null, optional)
- `description` (string | null, optional)
- `product_type` (string | null, optional)
- `return_policy` (string | null, optional)
- `selected_option` (string | null, optional)

## FAQ

### What does "Get a FACES product" do?

Read one product of the FACES beauty store (faces.com, which serves the UAE store faces.ae, prices in AED) from its page link or its product id (as Search FACES products returns them). Returns its brand, name, type, the selected size or shade, price, struck-through price, badges, each size or shade with its price, discount and stock, the delivery and pickup lines the page shows, the description, pictures, and the rating and review count when the page shows them. A product that no longer exists fails with a not found error.

### How do I automatically get a FACES product on faces.com?

Ask an AI agent connected to Reduck to run reduck/faces.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/faces.com/get-product

### Is there a faces.com API to get a FACES product?

You do not need one. "Get a FACES product" drives the real faces.com pages in a browser, so it works whether or not faces.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, badges, images, pickup, rating, options, currency, delivery, in_stock, condition, list_price, price_text, variant_id, description, availability, product_type, review_count, return_policy, shipping_price, selected_option.

### Do I need to be logged in to faces.com?

No. It only uses pages of faces.com that are reachable without signing in.

### Does it change anything on faces.com, or only read data?

It only reads. It looks things up on faces.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/faces.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/faces.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/faces.com/get-product
