# Get Container Store product

Automatically get Container Store product on containerstore.com. Get the details of one Container Store product: price, options and every variant with size and shipping status.

- Site: containerstore.com
- Address: `reduck/containerstore.com/get-product`
- Updated: 2026-12-28 (v6)
- Author: Reduck AI (reduck)

## About

Use it to check a product on containerstore.com from its id or link. You get the name, brand, category, price and list price, description, images, and each variant with its price in US dollars, dimensions and shipping status. An unknown id gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/containerstore.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/containerstore.com/get-product
```

## Input

- `product` (string, required): Product id (the productId in a product link, for example 10022942), as Search Container Store products gives it, or the product link.
- `zipCode` (string, optional): A US ZIP code to read the delivery for, as the page's shipping options box takes it, for example 10001. Omit for the ZIP code the site picks from the browser's address.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first, in USD: the sale price of the variant the page opens on (selected_variant_id), for the unit its price text names (each or package). Null when the page shows no price.
- `images` (array, required): The pictures of the page's gallery: those of the selected variant first, then those of the product. Video previews are left out.
- `currency` (string | null, required): The currency of price, as a code: USD. Null when price is null.
- `variants` (array, required)
- `brand` (string | null, optional)
- `coupon` (string | null, optional): Null: the product page shows no coupon or code.
- `pickup` (string | null, optional): The Store Pickup line of the page, for the store the site picks (for example "6 left at Century City").
- `rating` (number | null, optional): Average stars out of 5. Null when no one rated it.
- `on_sale` (boolean | null, optional)
- `options` (array, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional): The standard shipping line of the page's shipping options for ships_to, with its dates and condition, for example "Standard Shipping, Estimated Delivery January 11 - 13. Free shipping on orders $99 or more".
- `ships_to` (string | null, optional): The ZIP code the shipping options name: zipCode, or the one the site picks.
- `condition` (string | null, optional): Null: the page states no condition (the shop sells new items).
- `list_price` (number | null, optional): The regular price the page strikes through beside price when that variant is on sale, in USD. Null when it strikes none.
- `price_text` (string | null, optional): The price range of all variants, as the site writes it, for example "$5.59 - $86.30/ea.".
- `description` (string | null, optional)
- `availability` (string | null, optional): The Ship To Home line of the page, in its words (for example "10-12 Business Days"), else its Store Pickup line. Null when the page draws neither.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): Null: the page gives delivery a price only as a condition on the order, in delivery.
- `list_price_text` (string | null, optional): The regular price range of all variants, as the site writes it.
- `expedited_delivery` (string | null, optional)
- `selected_variant_id` (string | null, optional): The variant (SKU) the page opens on, whose price is price.

## FAQ

### What does "Get Container Store product" do?

Get one product of The Container Store (containerstore.com, US) by its id or link: name, brand, category, price and list price, description, images, its options (color, size and others) and every variant with its options, price in USD, dimensions and shipping status. An id that the site does not have gives an error that says so.

### How do I automatically get Container Store product on containerstore.com?

Ask an AI agent connected to Reduck to run reduck/containerstore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/containerstore.com/get-product

### Is there a containerstore.com API to get Container Store product?

You do not need one. "Get Container Store product" drives the real containerstore.com pages in a browser, so it works whether or not containerstore.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, coupon, images, pickup, rating, on_sale, options, category, currency, delivery, ships_to, variants, condition, list_price, price_text, description, availability, review_count, shipping_price, list_price_text, expedited_delivery, selected_variant_id.

### Do I need to be logged in to containerstore.com?

No. It only uses pages of containerstore.com that are reachable without signing in.

### Does it change anything on containerstore.com, or only read data?

It only reads. It looks things up on containerstore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/containerstore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/containerstore.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/containerstore.com/get-product
