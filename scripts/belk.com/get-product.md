# Get Belk product

Automatically get Belk product on belk.com. Get one Belk (belk.com, US) product by its id or link: name, brand, style number, sale price and price before the discount in USD, price label (for example Doorbuster), availability, pictures, description and details, categories, colors, sizes, and every color and size variant with whether it is in stock. Belk shows delivery options only once a size is chosen, so delivery is null. An id that Belk does not have gives an error that says so.

- Site: belk.com
- Address: `reduck/belk.com/get-product`
- Updated: 2026-12-18 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/belk.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/belk.com/get-product
```

## Input

- `product` (string, required): Product id (the code before .html in a product link, for example 180453572627HOD000001), as Search Belk products gives it, or the product link.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Sale price now, in USD (the lowest when it is a range).
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, null when nobody rated it.
- `currency` (string, required)
- `delivery` (string | null, required): Null: Belk shows its delivery options only once a size is chosen.
- `variants` (array, required)
- `condition` (string | null, required): Null: Belk sells new items and states no condition.
- `availability` (string | null, required): Belk's stock status of the product, for example InStock.
- `review_count` (number | null, required)
- `shipping_price` (number | null, required): Null: Belk shows its delivery options only once a size is chosen.
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `details` (array, optional)
- `image_url` (string | null, optional)
- `price_max` (number | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The struck-through price before the discount.
- `description` (string | null, optional)
- `price_label` (string | null, optional): The label beside the price, for example Doorbuster.
- `style_number` (string | null, optional)

## FAQ

### What does "Get Belk product" do?

Get one Belk (belk.com, US) product by its id or link: name, brand, style number, sale price and price before the discount in USD, price label (for example Doorbuster), availability, pictures, description and details, categories, colors, sizes, and every color and size variant with whether it is in stock. Belk shows delivery options only once a size is chosen, so delivery is null. An id that Belk does not have gives an error that says so.

### How do I automatically get Belk product on belk.com?

Ask an AI agent connected to Reduck to run reduck/belk.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belk.com/get-product

### Is there a belk.com API to get Belk product?

You do not need one. "Get Belk product" drives the real belk.com pages in a browser, so it works whether or not belk.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, sizes, colors, images, rating, details, currency, delivery, variants, condition, image_url, price_max, categories, list_price, description, price_label, availability, review_count, style_number, shipping_price.

### Do I need to be logged in to belk.com?

No. It only uses pages of belk.com that are reachable without signing in.

### Does it change anything on belk.com, or only read data?

It only reads. It looks things up on belk.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/belk.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/belk.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/belk.com/get-product
