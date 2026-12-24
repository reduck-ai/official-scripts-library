# Get Letoile UAE product

Automatically get Letoile UAE product on letoile.ae. Read one product of the Letoile UAE beauty store (letoile.ae) from its URL or its id (the handle that Search Letoile UAE products returns): name, brand, title, price in AED, the struck price before a discount with its badge, availability ("Sold out", or the page's stock note), the sizes or shades the page offers with the link of each, pictures, product code, description, specifications, breadcrumbs, and the delivery options the page lists (store pickup, courier, express) with the courier line as delivery. The site shows no ratings or reviews. A link that no longer leads to a product fails with a not_found error.

- Site: letoile.ae
- Address: `reduck/letoile.ae/get-product`
- Updated: 2026-12-21 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/letoile.ae/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/letoile.ae/get-product
```

## Input

- `id` (string, optional): The product's handle, the id that Search Letoile UAE products returns. Give url or id.
- `url` (string, optional): The product's page, for example https://letoile.ae/products/dolce-gabbana-dolce-lily-eau-de-toilette-eau-de-toilette-spray-75-ml-esh818295.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): Brand and title, as the page heading writes them.
- `price` (number | null, required)
- `images` (array, required)
- `rating` (null, required): Null: the site shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The courier delivery line, for example "Courier delivery: Free for orders from 100 AED".
- `ships_to` (null, required): Null: the page names no place for its delivery, which is one promise for the UAE.
- `condition` (null, required): Null: the site states no condition.
- `availability` (string | null, required): "Sold out" when the product cannot be bought, else the stock note the page shows under the price.
- `review_count` (null, required): Null: the site shows no reviews.
- `shipping_price` (null, required): Null: the page gives courier delivery as a condition on the order total ("Free for orders from 100 AED"), not a fixed price. delivery and delivery_options carry its words.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `title` (string | null, optional)
- `options` (array, optional)
- `variant` (string | null, optional): The selected variant, for example "Eau de toilette, spray 75 ml".
- `available` (boolean, optional)
- `list_price` (number | null, optional): The struck price before the discount. Null when the page shows none.
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `variant_id` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `discount_label` (string | null, optional)
- `specifications` (array, optional)
- `list_price_text` (string | null, optional)
- `delivery_options` (array, optional)

## FAQ

### What does "Get Letoile UAE product" do?

Read one product of the Letoile UAE beauty store (letoile.ae) from its URL or its id (the handle that Search Letoile UAE products returns): name, brand, title, price in AED, the struck price before a discount with its badge, availability ("Sold out", or the page's stock note), the sizes or shades the page offers with the link of each, pictures, product code, description, specifications, breadcrumbs, and the delivery options the page lists (store pickup, courier, express) with the courier line as delivery. The site shows no ratings or reviews. A link that no longer leads to a product fails with a not_found error.

### How do I automatically get Letoile UAE product on letoile.ae?

Ask an AI agent connected to Reduck to run reduck/letoile.ae/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/letoile.ae/get-product

### Is there a letoile.ae API to get Letoile UAE product?

You do not need one. "Get Letoile UAE product" drives the real letoile.ae pages in a browser, so it works whether or not letoile.ae offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, name, brand, price, title, images, rating, options, variant, currency, delivery, ships_to, available, condition, list_price, price_text, product_id, variant_id, breadcrumbs, description, availability, review_count, discount_label, shipping_price, specifications, list_price_text, delivery_options.

### Do I need to be logged in to letoile.ae?

No. It only uses pages of letoile.ae that are reachable without signing in.

### Does it change anything on letoile.ae, or only read data?

It only reads. It looks things up on letoile.ae and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/letoile.ae/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/letoile.ae/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/letoile.ae/get-product
