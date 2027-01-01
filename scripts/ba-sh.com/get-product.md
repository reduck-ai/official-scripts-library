# Get ba&sh product

Automatically get ba&sh product on ba-sh.com. Get one product of the ba&sh shop (ba-sh.com) from its link or its id: name, price, price before the discount, discount, pictures, colours with their links, sizes with their stock, size advice, description, composition, care, delivery line and breadcrumb. Each colour is a product of its own, with its own link. availability is the stock label of the page (sold out, last pieces), else the delivery line; sizes says which sizes are in stock. The shop shows no ratings or reviews. country sets the delivery country, which changes the store, its prices, its currency and its language. Without it, a link is read in its own store, and an id in the French one. A product that the store does not sell fails with an error that says so.

- Site: ba-sh.com
- Address: `reduck/ba-sh.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ba-sh.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ba-sh.com/get-product
```

## Input

- `id` (string, optional): The product id, from Search ba&sh products or at the end of a product link, for example 3664784951674. Give this or url.
- `url` (string, optional): The link of the product on ba-sh.com. Give this or id.
- `country` (string, optional): Country code of the delivery country, from those of the shop's country picker, for example FR, DE, GB, US or JP.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The delivery country the page names.
- `condition` (string | null, required)
- `list_price` (number | null, required): The price before the discount, struck through on the page. Null when there is none.
- `availability` (string | null, required): The sold-out line when no size is left, else the delivery line.
- `review_count` (integer | null, required): Null: the shop shows no reviews.
- `shipping_price` (number | null, required): 0 when the page says that delivery is free. Null when it gives no delivery price, as in the French store.
- `care` (array, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional): The colours of the product. Empty when it has only one.
- `discount` (string | null, optional): The discount as the page writes it, for example -20 %.
- `group_id` (string | null, optional): The shop's reference of the product in this colour, for all its sizes.
- `services` (array, optional): The delivery, return and payment notes under the product.
- `breadcrumb` (array, optional)
- `commitments` (string | null, optional)
- `composition` (array, optional)
- `description` (string | null, optional)
- `size_advice` (array, optional)
- `delivery_and_returns` (array, optional)

## FAQ

### What does "Get ba&sh product" do?

Get one product of the ba&sh shop (ba-sh.com) from its link or its id: name, price, price before the discount, discount, pictures, colours with their links, sizes with their stock, size advice, description, composition, care, delivery line and breadcrumb. Each colour is a product of its own, with its own link. availability is the stock label of the page (sold out, last pieces), else the delivery line; sizes says which sizes are in stock. The shop shows no ratings or reviews. country sets the delivery country, which changes the store, its prices, its currency and its language. Without it, a link is read in its own store, and an id in the French one. A product that the store does not sell fails with an error that says so.

### How do I automatically get ba&sh product on ba-sh.com?

Ask an AI agent connected to Reduck to run reduck/ba-sh.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ba-sh.com/get-product

### Is there a ba-sh.com API to get ba&sh product?

You do not need one. "Get ba&sh product" drives the real ba-sh.com pages in a browser, so it works whether or not ba-sh.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, care, name, color, price, sizes, badges, colors, coupon, images, rating, currency, delivery, discount, group_id, services, ships_to, condition, breadcrumb, list_price, commitments, composition, description, size_advice, availability, review_count, shipping_price, delivery_and_returns.

### Do I need to be logged in to ba-sh.com?

No. It only uses pages of ba-sh.com that are reachable without signing in.

### Does it change anything on ba-sh.com, or only read data?

It only reads. It looks things up on ba-sh.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ba-sh.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ba-sh.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ba-sh.com/get-product
