# Get Baumax.cz product

Automatically get Baumax.cz product on baumax.cz. Fetch one product page of the Czech DIY and furniture store Baumax.cz, by its URL or its id. Returns its name, code, brand, price in Czech crowns with its unit (and the price of a pack for goods sold by the m2), regular price and lowest price of the last 30 days when it is on offer, the dates of the offer, pictures, stock line, expected lead time, delivery and pickup options with their prices, colours, sizes and other options, attributes, description and breadcrumb. delivery and shipping_price are the first delivery option the page lists, usually the courier for the whole of Czechia, and ships_to is the place it names; both are null for a product that can only be collected in a store. For a product with options to choose, such as a door, price is the one the page shows first, and an option can add to it. The site has no ratings, reviews or condition. An id that does not exist fails with an error that says so.

- Site: baumax.cz
- Address: `reduck/baumax.cz/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/baumax.cz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/baumax.cz/get-product
```

## Input

- `url` (string, optional): The product's URL, as Search Baumax.cz products gives it (https://www.baumax.cz/vrobek/komoda-alto,192671.html). Give this or product_id.
- `product_id` (string, optional): The product's id, the number at the end of its URL (192671). Give this or url.

## Output

- `id` (string, required)
- `url` (string, required)
- `code` (string | null, required)
- `deal` (object | null, required)
- `name` (string, required)
- `unit` (string | null, required): What the price is for, as the page writes it: ks (piece), m2, bal. (pack).
- `brand` (string | null, required)
- `price` (number | null, required): The price to pay for one unit, as the page shows it first.
- `badges` (array, required)
- `coupon` (string | null, required): Null: a product page shows no coupon or code. The site's discounts are already in the price.
- `images` (array, required)
- `rating` (number | null, required): Null: the site has no ratings.
- `options` (array, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The first delivery option the page lists, in its words. Null when the product is only for pickup, or not sold online.
- `ships_to` (string | null, required): The place that the delivery line names, in its words.
- `condition` (string | null, required): Null: the page states no condition.
- `lead_time` (string | null, required): The expected lead time, in the page's words. For a delivery the site adds 2 to 5 working days.
- `pack_unit` (string | null, required)
- `attributes` (object, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck-through regular price, null when the product is not on offer.
- `pack_price` (number | null, required): The price of one pack, for goods priced by the m2 and sold by the pack.
- `description` (string | null, required)
- `availability` (string | null, required): The stock line, in the page's words: zboží je dostupné (available), zboží na objednávku (to order), pouze v kamenných obchodech (in stores only), momentálně nedostupné (unavailable now).
- `review_count` (integer | null, required): Null: the site has no reviews.
- `pickup_options` (array, required)
- `shipping_price` (number | null, required): The price of the delivery in delivery.
- `can_add_to_cart` (boolean, required)
- `delivery_options` (array, required)
- `lowest_price_30d` (number | null, required): The previous price the page shows: the lowest of the 30 days before the discount.
- `related_products` (array, required): Products the page offers to add with this one, such as the frame of a door.

## FAQ

### What does "Get Baumax.cz product" do?

Fetch one product page of the Czech DIY and furniture store Baumax.cz, by its URL or its id. Returns its name, code, brand, price in Czech crowns with its unit (and the price of a pack for goods sold by the m2), regular price and lowest price of the last 30 days when it is on offer, the dates of the offer, pictures, stock line, expected lead time, delivery and pickup options with their prices, colours, sizes and other options, attributes, description and breadcrumb. delivery and shipping_price are the first delivery option the page lists, usually the courier for the whole of Czechia, and ships_to is the place it names; both are null for a product that can only be collected in a store. For a product with options to choose, such as a door, price is the one the page shows first, and an option can add to it. The site has no ratings, reviews or condition. An id that does not exist fails with an error that says so.

### How do I automatically get Baumax.cz product on baumax.cz?

Ask an AI agent connected to Reduck to run reduck/baumax.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baumax.cz/get-product

### Is there a baumax.cz API to get Baumax.cz product?

You do not need one. "Get Baumax.cz product" drives the real baumax.cz pages in a browser, so it works whether or not baumax.cz offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns id, url, code, deal, name, unit, brand, price, badges, coupon, images, rating, options, currency, delivery, ships_to, condition, lead_time, pack_unit, attributes, breadcrumb, list_price, pack_price, description, availability, review_count, pickup_options, shipping_price, can_add_to_cart, delivery_options, lowest_price_30d, related_products.

### Do I need to be logged in to baumax.cz?

No. It only uses pages of baumax.cz that are reachable without signing in.

### Does it change anything on baumax.cz, or only read data?

It only reads. It looks things up on baumax.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/baumax.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/baumax.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/baumax.cz/get-product
