# Get Argos product

Automatically get Argos product on argos.co.uk. Get one Argos product with its price in pounds, rating, images, specifications, stock and delivery details.

- Site: argos.co.uk
- Address: `reduck/argos.co.uk/get-product`
- Updated: 2026-12-18 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy, or to track its price. Give the product number or link. You also get every version of the product, such as color or size, with its own number and price. An unknown product number fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/argos.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/argos.co.uk/get-product
```

## Input

- `product` (string, required): Argos product number (the product_id of Search Argos products, the number after /product/ in a link), or the product link itself.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Price in pounds sterling (GBP), VAT included.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated the product.
- `currency` (string, required): The currency of price, as a code: GBP.
- `delivery` (string | null, required): Null: the product page shows no delivery line without a postcode.
- `condition` (null, required): Always null: an Argos product page states no condition.
- `requested` (string, required)
- `product_id` (string, required)
- `availability` (string | null, required): Null: without a postcode the product page shows no stock and no delivery or collection line (it asks for a postcode). out_of_stock, deliverable and collectable give what the site's data says.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price without a postcode. delivery_cost gives the cost in the site's data; Search Argos products gives the delivery line of the product's card.
- `ean` (string | null, optional): EAN barcode.
- `brand` (string | null, optional)
- `seller` (string | null, optional): Argos, or the partner seller's name.
- `variants` (array, optional): Every version of the product (color, size), this one included, each with its own product number. Empty when there is one version.
- `image_url` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): Earlier price in pounds shown struck through, null when none.
- `offer_text` (string | null, optional): The offer line, as Argos writes it, for example "Save £5.00".
- `collectable` (boolean | null, optional): It can be collected in a store.
- `deliverable` (boolean | null, optional): Argos can deliver it.
- `description` (string | null, optional): Description and specifications as plain text, list items starting with "- ".
- `out_of_stock` (boolean | null, optional): True when Argos shows it out of stock everywhere.
- `delivery_cost` (number | null, optional): Delivery cost in pounds.
- `free_delivery` (boolean | null, optional)

## FAQ

### What does "Get Argos product" do?

Fetch one Argos (argos.co.uk) product page by product number or product link. Returns title, link, brand, barcode number, price and earlier price in pounds sterling, offer text, rating and review count, main image and all images, description with specifications as plain text, category path, delivery and store collection flags, out-of-stock flag, delivery cost, seller, and every version of the product (color, size) with its own product number and price. An unknown product number fails with an error that says so.

### How do I automatically get Argos product on argos.co.uk?

Ask an AI agent connected to Reduck to run reduck/argos.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/argos.co.uk/get-product

### Is there a argos.co.uk API to get Argos product?

You do not need one. "Get Argos product" drives the real argos.co.uk pages in a browser, so it works whether or not argos.co.uk offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns ean, url, name, brand, price, images, rating, seller, currency, delivery, variants, condition, image_url, requested, breadcrumb, list_price, offer_text, product_id, collectable, deliverable, description, availability, out_of_stock, review_count, delivery_cost, free_delivery, shipping_price.

### Do I need to be logged in to argos.co.uk?

No. It only uses pages of argos.co.uk that are reachable without signing in.

### Does it change anything on argos.co.uk, or only read data?

It only reads. It looks things up on argos.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/argos.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/argos.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/argos.co.uk/get-product
