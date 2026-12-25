# Get an AutoZone product

Automatically get an AutoZone product on autozone.com. Get the details of an AutoZone part: price, stock for delivery and store pickup, and specifications.

- Site: autozone.com
- Address: `reduck/autozone.com/get-product`
- Updated: 2026-12-24 (v5)
- Author: Reduck AI (reduck)

## About

Give the product id or link. You get the name, price, rating, images, brand, part number, specifications and features. Use it to check if a part is in stock before you order it. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autozone.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autozone.com/get-product
```

## Input

- `product` (string, required): AutoZone product id (the number at the end of a product link, e.g. 663640, as returned by search-products) or a product link https://www.autozone.com/p/<name>/<id>.
- `zipCode` (string, optional): A US ZIP code: the store the site's store finder lists first for it becomes the store for pickup, price and delivery. Without it, the store the site picks for the browser.

## Output

- `id` (string, required)
- `url` (string | null, required)
- `name` (string | null, required)
- `price` (number | null, required): The price the page draws: the deal price when the product is on a deal.
- `images` (array, required)
- `currency` (string, required)
- `availability` (string | null, required): The pickup or delivery line of the option the page selects, as the page writes it ("In-Store Pickup Ready tomorrow FREE").
- `specifications` (array, required)
- `brand` (string | null, optional)
- `rating` (number | null, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional): The Home Delivery line as the page writes it ("Get it Dec. 26 FREE over $35").
- `features` (array, optional)
- `ships_to` (string | null, optional): The store the page names for pickup and delivery ("745 Secaucus Rd").
- `warranty` (string | null, optional)
- `condition` (string | null, optional)
- `sub_brand` (string | null, optional)
- `list_price` (number | null, optional): The regular price the page strikes through, or the former price the site gives; else null.
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `fulfillment` (object, optional)
- `part_number` (string | null, optional)
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional): The site's own label for the product's deal, when it gives one ("Save $10").
- `shipping_price` (number | null, optional): 0 when the page says home delivery is free; null when it is free only over a basket amount or the page shows no price.
- `vehicle_fitment` (string | null, optional): VEHICLE_SPECIFIC or UNIVERSAL, as the site labels it.

## FAQ

### What does "Get an AutoZone product" do?

Read one AutoZone product by its id or product link: name, price, stock for ship-to-home and store pickup, rating, images, brand, part number, specifications and features.

### How do I automatically get an AutoZone product on autozone.com?

Ask an AI agent connected to Reduck to run reduck/autozone.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com/get-product

### Is there a autozone.com API to get an AutoZone product?

You do not need one. "Get an AutoZone product" drives the real autozone.com pages in a browser, so it works whether or not autozone.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, images, rating, category, currency, delivery, features, ships_to, warranty, condition, sub_brand, list_price, breadcrumbs, description, fulfillment, part_number, availability, review_count, discount_label, shipping_price, specifications, vehicle_fitment.

### Do I need to be logged in to autozone.com?

No. It only uses pages of autozone.com that are reachable without signing in.

### Does it change anything on autozone.com, or only read data?

It only reads. It looks things up on autozone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autozone.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autozone.com/get-product
