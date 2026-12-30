# Get an AutoZone Mexico product

Automatically get an AutoZone Mexico product on autozone.com.mx. Read one autozone.com.mx product by its SKU or link: name, price in Mexican pesos, price before a discount, refundable core deposit, pickup line of the store the price is for, rating and reviews, pictures, brand, part number, options with the SKU of each variant, specifications, features, description and warranty. zipCode, a postcode of Mexico, sets the nearest store (default: a store in central Mexico City). The site sells for pickup in store, so shipping_price and delivery are null. A SKU that does not exist is refused.

- Site: autozone.com.mx
- Address: `reduck/autozone.com.mx/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/autozone.com.mx/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/autozone.com.mx/get-product
```

## Input

- `product` (string, required): The SKU (392033, the id of search-products) or a product link https://www.autozone.com.mx/p/<name>/392033.
- `zipCode` (string, optional): A postcode of Mexico (64000): the store the site's finder lists first for it sets the price and the stock. Default: a store in central Mexico City.

## Output

- `id` (string, required)
- `url` (string | null, required)
- `name` (string | null, required)
- `price` (number | null, required): The price the page shows, the reduced one when there is a discount, without the core deposit. Null when the store has no price for it.
- `coupon` (string | null, required): The offer the shopper picks in the page's "Ver Ofertas Disponibles" panel to pay less than price, in the site's words ("Compra una amarra y llevate la segunda al 25% de descuento"); several are joined by " | ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the site sells for pickup in store and shows no delivery line.
- `ships_to` (string | null, required): The store the page names: price and stock are for it.
- `condition` (string | null, required): Null: the site states no condition.
- `list_price` (number | null, required): The price before the discount, struck through on the page. Null without a discount.
- `availability` (string | null, required): The pickup line of the page, in the site's words ("Disponible | Av. Dr Erazo # 6").
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the site sells for pickup in store and shows no delivery price.
- `brand` (string | null, optional)
- `store` (object | null, optional)
- `options` (array, optional)
- `reviews` (array | null, optional): The 20 most recent reviews at most. Null when the page did not load them.
- `category` (string | null, optional)
- `features` (array, optional)
- `variants` (array, optional): The products the options lead to.
- `warranty` (string | null, optional)
- `sub_brand` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `part_number` (string | null, optional)
- `core_deposit` (number | null, optional): Refundable deposit for the old part (depósito de casco), paid on top of price.
- `discount_label` (string | null, optional): What the page writes beside the price: the saving ("ahorra $200.00") or "Liquidación". Null when it writes none.
- `specifications` (array, optional)
- `vehicle_fitment` (string | null, optional): VEHICLE_SPECIFIC or UNIVERSAL, as the site labels it.
- `promotion_available` (boolean | null, optional): True when the site has an offer on the product: a reduced price, or a bundle or second-item offer that coupon gives.

## FAQ

### What does "Get an AutoZone Mexico product" do?

Read one autozone.com.mx product by its SKU or link: name, price in Mexican pesos, price before a discount, refundable core deposit, pickup line of the store the price is for, rating and reviews, pictures, brand, part number, options with the SKU of each variant, specifications, features, description and warranty. zipCode, a postcode of Mexico, sets the nearest store (default: a store in central Mexico City). The site sells for pickup in store, so shipping_price and delivery are null. A SKU that does not exist is refused.

### How do I automatically get an AutoZone Mexico product on autozone.com.mx?

Ask an AI agent connected to Reduck to run reduck/autozone.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com.mx/get-product

### Is there a autozone.com.mx API to get an AutoZone Mexico product?

You do not need one. "Get an AutoZone Mexico product" drives the real autozone.com.mx pages in a browser, so it works whether or not autozone.com.mx offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, store, coupon, images, rating, options, reviews, category, currency, delivery, features, ships_to, variants, warranty, condition, sub_brand, list_price, breadcrumbs, description, part_number, availability, core_deposit, review_count, discount_label, shipping_price, specifications, vehicle_fitment, promotion_available.

### Do I need to be logged in to autozone.com.mx?

No. It only uses pages of autozone.com.mx that are reachable without signing in.

### Does it change anything on autozone.com.mx, or only read data?

It only reads. It looks things up on autozone.com.mx and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/autozone.com.mx/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/autozone.com.mx/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/autozone.com.mx/get-product
