# Get David Jones product

Automatically get David Jones product on davidjones.com. Read one product of davidjones.com (Australia, prices in AUD) from its link or its id: brand, name, price, price before the discount and the saving as the page writes it, colours and sizes with what is available, pictures, description, the stock or delivery-only line, the delivery line the page shows, and the average rating with its review count. When David Jones refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: davidjones.com
- Address: `reduck/davidjones.com/get-product`
- Updated: 2026-12-18 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/davidjones.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/davidjones.com/get-product
```

## Input

- `url` (string, required): The product's link (https://www.davidjones.com/product/...-28888771) or its id (28888771), as Search David Jones products gives them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first (the sale price when there is one; the lowest of a range).
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line the page shows under the price, for example "Free Standard Delivery on orders over $100*". Null when it shows none.
- `condition` (string | null, required)
- `availability` (string | null, required): The page's out-of-stock line, else its line saying the item is only for delivery or only for Click & Collect. Null when the page shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives delivery prices only under a condition (an order total) or in its delivery panel.
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `sizes` (array, optional): The sizes of the selected colour.
- `colour` (string | null, optional): The colour the page shows selected.
- `colours` (array, optional)
- `in_stock` (boolean | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `price_type` (string | null, optional): The site's kind of price, for example ON_DISCOUNT, INTRODUCTORY_OFFER or STANDARD.
- `can_deliver` (boolean | null, optional)
- `description` (string | null, optional)
- `discount_label` (string | null, optional)
- `list_price_text` (string | null, optional)
- `can_click_collect` (boolean | null, optional)

## FAQ

### What does "Get David Jones product" do?

Read one product of davidjones.com (Australia, prices in AUD) from its link or its id: brand, name, price, price before the discount and the saving as the page writes it, colours and sizes with what is available, pictures, description, the stock or delivery-only line, the delivery line the page shows, and the average rating with its review count. When David Jones refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get David Jones product on davidjones.com?

Ask an AI agent connected to Reduck to run reduck/davidjones.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidjones.com/get-product

### Is there a davidjones.com API to get David Jones product?

You do not need one. "Get David Jones product" drives the real davidjones.com pages in a browser, so it works whether or not davidjones.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, badge, brand, price, sizes, colour, images, rating, colours, currency, delivery, in_stock, condition, list_price, price_text, price_type, can_deliver, description, availability, review_count, discount_label, shipping_price, list_price_text, can_click_collect.

### Do I need to be logged in to davidjones.com?

No. It only uses pages of davidjones.com that are reachable without signing in.

### Does it change anything on davidjones.com, or only read data?

It only reads. It looks things up on davidjones.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/davidjones.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/davidjones.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/davidjones.com/get-product
