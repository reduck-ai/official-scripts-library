# Get Consumer Cellular product

Automatically get Consumer Cellular product on consumercellular.com. Read one phone or device of Consumer Cellular (consumercellular.com) from its URL or its product id (as search-products returns them). Returns its name, brand, category, tagline, description and specs, then what the page shows for the variant it selects first: price, struck-through regular price, monthly payment, condition (New or Certified Refurbished), colour, size, stock line, free shipping line, and the monthly service or data plan the device needs on top. Also returns every variant with its own price and stock, the colours and sizes, the pictures, manuals, protection plans and the trade-in offer. When every variant is out of stock the page selects none, so condition, colour and sku are null. The shop shows no rating, no review and no delivery place. A product id the shop does not sell fails with a clear error.

- Site: consumercellular.com
- Address: `reduck/consumercellular.com/get-product`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/consumercellular.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/get-product
```

## Input

- `product` (string, required): The product URL (https://www.consumercellular.com/shopping/details/<id>) or its product id, e.g. iris_easy_flip_2, as search-products returns them.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): The Full Price Today the page shows, for the variant it selects first. Null when the page shows none (Bring Your Own Device).
- `coupon` (string | null, required): What to do to pay less than price, in the page's words. Null when the page shows none: the shop's pages have shown none so far. A trade-in offer is in trade_in_text.
- `images` (array, required): The pictures of the page's gallery, for the colour it selects, main one first.
- `rating` (number | null, required): Null: the page shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, as written. Null when it shows none.
- `ships_to` (string | null, required): Null: the shop names no delivery place, its delivery is one promise for the United States.
- `variants` (array, required): Every variant, in the site's order.
- `condition` (string | null, required): New or Certified Refurbished: the device type the page selects. Null when it selects none.
- `requested` (string, required): The product the caller passed.
- `list_price` (number | null, required): The price the page strikes through beside price. Null when it strikes none.
- `product_id` (string, required)
- `availability` (string | null, required): The stock line of the page, as written (Out Of Stock, Backorder), else its delivery line. Null when the page shows neither.
- `review_count` (integer | null, required): Null: the page shows no review.
- `shipping_price` (number | null, required): 0 when the page has its free shipping line. Null when it shows none (IRIS Ally).
- `sku` (string | null, optional): The site's equipment id of the selected variant, as add_to_cart takes it.
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `specs` (array, optional): The spec lines of the page, e.g. size, weight, battery life.
- `colors` (array, optional)
- `manuals` (array, optional)
- `on_sale` (boolean | null, optional): Null when the page selects no variant.
- `tagline` (string | null, optional)
- `category` (string | null, optional): The category of the breadcrumb, e.g. Flip Phone.
- `features` (array, optional): The site's feature flags, e.g. Is5GCapable.
- `conditions` (array, optional)
- `full_title` (string | null, optional): Brand and name together.
- `price_note` (string | null, optional): What the page says price leaves out, e.g. taxes and fees.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `disclaimers` (array, optional)
- `can_purchase` (boolean | null, optional): For the selected variant. Null when the page selects none.
- `installments` (integer | null, optional)
- `key_features` (array, optional)
- `stock_status` (string | null, optional): The site's stock state of the selected variant: InStock, OutOfStock or Backorder. Null when the page selects no variant, as when all are out of stock.
- `trade_in_text` (string | null, optional): The trade-in offer of the page, as written.
- `due_today_text` (string | null, optional)
- `list_price_text` (string | null, optional)
- `protection_plans` (array, optional)
- `service_plan_text` (string | null, optional): The monthly service the device needs on top of its price, as the page writes it, e.g. Wearable Service $5/Month. Null when the page shows none.
- `monthly_price_text` (string | null, optional)
- `plan_requirement_text` (string | null, optional): What the page asks to buy with the device, e.g. Data plan is required for purchase.

## FAQ

### What does "Get Consumer Cellular product" do?

Read one phone or device of Consumer Cellular (consumercellular.com) from its URL or its product id (as search-products returns them). Returns its name, brand, category, tagline, description and specs, then what the page shows for the variant it selects first: price, struck-through regular price, monthly payment, condition (New or Certified Refurbished), colour, size, stock line, free shipping line, and the monthly service or data plan the device needs on top. Also returns every variant with its own price and stock, the colours and sizes, the pictures, manuals, protection plans and the trade-in offer. When every variant is out of stock the page selects none, so condition, colour and sku are null. The shop shows no rating, no review and no delivery place. A product id the shop does not sell fails with a clear error.

### How do I automatically get Consumer Cellular product on consumercellular.com?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/get-product

### Is there a consumercellular.com API to get Consumer Cellular product?

You do not need one. "Get Consumer Cellular product" drives the real consumercellular.com pages in a browser, so it works whether or not consumercellular.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns sku, url, name, size, brand, color, price, sizes, specs, colors, coupon, images, rating, manuals, on_sale, tagline, category, currency, delivery, features, ships_to, variants, condition, requested, conditions, full_title, list_price, price_note, price_text, product_id, description, disclaimers, availability, can_purchase, installments, key_features, review_count, stock_status, trade_in_text, due_today_text, shipping_price, list_price_text, protection_plans, service_plan_text, monthly_price_text, plan_requirement_text.

### Do I need to be logged in to consumercellular.com?

No. It only uses pages of consumercellular.com that are reachable without signing in.

### Does it change anything on consumercellular.com, or only read data?

It only reads. It looks things up on consumercellular.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/consumercellular.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/consumercellular.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/consumercellular.com/get-product
