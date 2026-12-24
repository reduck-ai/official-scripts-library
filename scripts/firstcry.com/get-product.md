# Get FirstCry product

Automatically get FirstCry product on firstcry.com. Read one FirstCry India product from its URL or its id: name, price and MRP in rupees, discount, pictures, rating and rating count, badges, the size and pack options with the one selected, whether it is in stock, and the reviews its page shows. With an Indian pincode, it also gives the delivery line, its cost and the place it is for; without one, these come back null. A product out of stock shows no delivery line. A link that opens no product, or another product, fails with what the page showed.

- Site: firstcry.com
- Address: `reduck/firstcry.com/get-product`
- Updated: 2026-12-23 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/firstcry.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/firstcry.com/get-product
```

## Input

- `id` (string, optional): The product id (the number before /product-detail in its URL), when no URL is given.
- `url` (string, optional): The product's page, e.g. https://www.firstcry.com/huggies/huggies-complete-comfort-wonder-pants-indias-fastest-absorbing-diaper-xxl-size-96-diapers/19876850/product-detail, as search-products returns it.
- `zipCode` (string, optional): The Indian pincode to deliver to, e.g. "560001". Without it, the page shows no delivery line.

## Output

- `id` (string | null, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The sale price the page shows first, in rupees.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5.
- `reviews` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line for the pincode, with its cost when the page gives one. Null without a pincode.
- `ships_to` (string | null, required): The pincode the page shows its delivery line for. Null when it shows none.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `badges` (array, optional)
- `options` (array, optional)
- `discount` (string | null, optional): The discount label as the page writes it, e.g. "40% OFF".
- `in_stock` (boolean | null, optional): False when the page offers to notify the shopper instead of selling the product.
- `list_price` (number | null, optional): The struck-through MRP, when the page shows one.

## FAQ

### What does "Get FirstCry product" do?

Read one FirstCry India product from its URL or its id: name, price and MRP in rupees, discount, pictures, rating and rating count, badges, the size and pack options with the one selected, whether it is in stock, and the reviews its page shows. With an Indian pincode, it also gives the delivery line, its cost and the place it is for; without one, these come back null. A product out of stock shows no delivery line. A link that opens no product, or another product, fails with what the page showed.

### How do I automatically get FirstCry product on firstcry.com?

Ask an AI agent connected to Reduck to run reduck/firstcry.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/firstcry.com/get-product

### Is there a firstcry.com API to get FirstCry product?

You do not need one. "Get FirstCry product" drives the real firstcry.com pages in a browser, so it works whether or not firstcry.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, price, badges, images, rating, options, reviews, currency, delivery, discount, in_stock, ships_to, condition, list_price, availability, review_count, shipping_price.

### Do I need to be logged in to firstcry.com?

No. It only uses pages of firstcry.com that are reachable without signing in.

### Does it change anything on firstcry.com, or only read data?

It only reads. It looks things up on firstcry.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/firstcry.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/firstcry.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/firstcry.com/get-product
