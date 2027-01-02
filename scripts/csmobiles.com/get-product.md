# Get CSMobiles product

Automatically get CSMobiles product on csmobiles.com. Reads one product of csmobiles.com (a Spanish electronics shop, prices in EUR) from its URL or its id (the product_id of search-products), in the shop's store for Spain, Portugal, France, Germany or Italy (`country`): name, brand, reference, EAN, condition, price and the price before a discount when the shop shows one, stock, availability, shipping price and the place it is for, delivery line, badges, breadcrumb, pictures, short and long description, and the product safety table. The shop shows no rating and no review on its products.

- Site: csmobiles.com
- Address: `reduck/csmobiles.com/get-product`
- Updated: 2026-12-29 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/csmobiles.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/get-product
```

## Input

- `url` (string, optional): The URL of the product page on csmobiles.com, as search-products returns it.
- `country` (string, optional): The country to deliver to, among those of the shop's store menu: the page is read in that country's store, in its language, with its shipping price. Without it, the store of the url, else Spain.
- `product_id` (string, optional): The id of the product, as search-products returns it (for example 237435). Give url or product_id.

## Output

- `url` (string, required): The canonical page of the product.
- `name` (string, required)
- `brand` (string | null, required)
- `ean13` (string | null, required)
- `price` (number | null, required): The price the shop asks now, VAT included. Null when the page shows no price.
- `stock` (integer | null, required): The units in stock the shop gives.
- `badges` (array, required)
- `coupon` (string | null, required): What to do to pay less than the price, such as a discount for a quantity, as the page writes it. Null when the page shows none.
- `images` (array, required): Every picture of the gallery at the size the page draws, the main picture first.
- `rating` (number | null, required): Null: the shop shows no rating of its products.
- `currency` (string, required)
- `delivery` (string | null, required): The delivery estimate of the page, with its dates and carrier. Null when the page shows none, as for a product out of stock.
- `discount` (string | null, required): The discount as the shop shows it (for example -10%). Null without a discount.
- `shipping` (string | null, required): The shipping line of the page, for example desde 19,90 € de envío para Península (España).
- `ships_to` (string | null, required): The place the shipping line names, for example Península (España) or Portugal Continental. Null when the page names none.
- `can_order` (boolean, required)
- `condition` (string | null, required): The condition as the page writes it, for example Nuevo or Reacondicionado.
- `image_url` (string | null, required)
- `reference` (string | null, required): The shop's reference (manufacturer part number).
- `breadcrumb` (array, required): The category path of the page, from the home page to the product.
- `list_price` (number | null, required): The price before the discount, when the shop shows a discount. Null otherwise.
- `product_id` (string, required)
- `description` (string | null, required): The long description, as text.
- `safety_info` (object, required): The rows of the product safety table (manufacturer, country, address), as the page names them.
- `availability` (string | null, required): The stock line of the page (Últimas unidades en stock, Fuera de stock), else its delivery line.
- `review_count` (integer | null, required): Null: the shop shows no reviews of its products.
- `condition_code` (string | null, required): The shop's condition code: new, used or refurbished.
- `shipping_price` (number | null, required): The amount of the shipping line, which the shop gives as a starting price (desde 19,90 €). 0 when it is free, null when the page shows none.
- `availability_code` (string | null, required): The shop's availability code, for example in_stock, last_remaining_items or unavailable.
- `availability_text` (string | null, required): The stock line of the page, for example Últimas unidades en stock. Null when the page shows none.
- `description_short` (array, required): The points of the short description next to the price.

## FAQ

### What does "Get CSMobiles product" do?

Reads one product of csmobiles.com (a Spanish electronics shop, prices in EUR) from its URL or its id (the product_id of search-products), in the shop's store for Spain, Portugal, France, Germany or Italy (`country`): name, brand, reference, EAN, condition, price and the price before a discount when the shop shows one, stock, availability, shipping price and the place it is for, delivery line, badges, breadcrumb, pictures, short and long description, and the product safety table. The shop shows no rating and no review on its products.

### How do I automatically get CSMobiles product on csmobiles.com?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/get-product

### Is there a csmobiles.com API to get CSMobiles product?

You do not need one. "Get CSMobiles product" drives the real csmobiles.com pages in a browser, so it works whether or not csmobiles.com offers an API for this.

### What information do I need to provide?

Optional: url, country, product_id.

### What does it return?

It returns url, name, brand, ean13, price, stock, badges, coupon, images, rating, currency, delivery, discount, shipping, ships_to, can_order, condition, image_url, reference, breadcrumb, list_price, product_id, description, safety_info, availability, review_count, condition_code, shipping_price, availability_code, availability_text, description_short.

### Do I need to be logged in to csmobiles.com?

No. It only uses pages of csmobiles.com that are reachable without signing in.

### Does it change anything on csmobiles.com, or only read data?

It only reads. It looks things up on csmobiles.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/csmobiles.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/csmobiles.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/csmobiles.com/get-product
