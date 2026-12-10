# Get Banggood product

Automatically get Banggood product on banggood.com. Read one Banggood product from its URL or its id, for the variant and warehouse the URL selects (its ID and cur_warehouse parameters): name with the variant, URL, images, the price the page shows and the price before discount (numbers and Banggood's labels), discount percent, currency, availability, the selected shipping option's price and delivery line, every shipping option with its cost and delivery estimate, rating with review count and star breakdown, units sold, stock and processing time, ship-from warehouse and the warehouses offered, the option groups (e.g. Color) with each value and which is selected, every variant with the link that selects it, breadcrumb categories and the specification list. The page shows the price of the selected variant only: to get the price of another variant, run the script on that variant's link. Prices are in the currency the page shows: the one the URL names (currency=EUR), else the one the browser last used on Banggood. An id Banggood does not have is refused with an error. The written reviews are read by get-product-reviews.

- Site: banggood.com
- Address: `reduck/banggood.com/get-product`
- Updated: 2026-12-09 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/banggood.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/banggood.com/get-product
```

## Input

- `product` (string, required): The product's Banggood URL (…-p-<id>.html, as search-products or list_deals return it), or its numeric id.

## Output

- `url` (string, required): The page read, with the variant (ID) and warehouse (cur_warehouse) it selects.
- `name` (string, required): The title the page shows, with the selected variant's option values at its end when the product has variants.
- `images` (array, required)
- `options` (array, required): The option groups (e.g. Color, Plug Type), each value with `selected` for the selected variant and `available` false when the page greys it out (not sold in that combination from this warehouse).
- `product_id` (string, required)
- `price` (number | null, optional): The price the page shows the buyer for the selected variant, from the selected warehouse, in `currency`: the big price, the one Google Shopping lists. It includes the VAT the page says it includes. It is before a New User Bonus or a coupon. Null when the page shows no price.
- `stock` (integer | null, optional): Units in stock that Banggood states.
- `rating` (number | null, optional): Average review score out of 5.
- `ship_to` (string | null, optional): Country code the shipping options are for.
- `currency` (string | null, optional): The currency of every price, as a code (EUR, USD). The currency the page shows: the one the link names (currency=EUR), else the one the browser last used on Banggood.
- `delivery` (string | null, optional): The delivery lines of the selected shipping option, in the page's words: the cost, the destination and carrier, and the delivery estimate.
- `shipping` (array, optional): Every shipping option to `ship_to` from the selected warehouse. `price` is in `currency`, 0 when the page says free; `default` marks the one the page selects.
- `variants` (array, optional): Every variant the page offers: its options and the link that selects it. The page gives no price for a variant that is not selected: run this script on its `url` to read its price.
- `base_name` (string | null, optional): The product's name without the variant's option values.
- `deal_type` (string | null, optional): Banggood's own name for the promotion the price comes from, e.g. flashdeal.
- `warehouse` (string | null, optional): Warehouse code of this offer, e.g. CN, CZ (EU) or USA.
- `categories` (array, optional): The breadcrumb, from the top category down.
- `list_price` (number | null, optional): The struck-through price the page shows beside `price`, in `currency`. Null when the page shows none.
- `sold_count` (integer | null, optional)
- `variant_id` (string | null, optional): Banggood's id of the selected variant (POA…), as in `variants`.
- `warehouses` (array, optional): Each warehouse the product ships from. Pass its code as cur_warehouse in the URL to read its offer.
- `price_label` (string | null, optional): `price` as the page writes it, e.g. "88,83€".
- `availability` (string | null, optional): The stock line of the selected variant at the selected warehouse, in the page's words, e.g. "In stock." or "Nachschub." (restock).
- `review_count` (integer | null, optional)
- `stock_message` (string | null, optional): As the page writes it, e.g. "In stock.".
- `shipping_price` (number | null, optional): The cost of the shipping option the page selects, to `ship_to`, in `currency`. 0 when the page says shipping is free.
- `specifications` (array, optional)
- `processing_time` (string | null, optional): e.g. "Ships in 24 hours".
- `discount_percent` (integer | null, optional): Banggood's discount in percent, shown as "-44%" beside the prices.
- `list_price_label` (string | null, optional): `list_price` as the page writes it, e.g. "157,31€".
- `rating_breakdown` (object | null, optional)

## FAQ

### What does "Get Banggood product" do?

Read one Banggood product from its URL or its id, for the variant and warehouse the URL selects (its ID and cur_warehouse parameters): name with the variant, URL, images, the price the page shows and the price before discount (numbers and Banggood's labels), discount percent, currency, availability, the selected shipping option's price and delivery line, every shipping option with its cost and delivery estimate, rating with review count and star breakdown, units sold, stock and processing time, ship-from warehouse and the warehouses offered, the option groups (e.g. Color) with each value and which is selected, every variant with the link that selects it, breadcrumb categories and the specification list. The page shows the price of the selected variant only: to get the price of another variant, run the script on that variant's link. Prices are in the currency the page shows: the one the URL names (currency=EUR), else the one the browser last used on Banggood. An id Banggood does not have is refused with an error. The written reviews are read by get-product-reviews.

### How do I automatically get Banggood product on banggood.com?

Ask an AI agent connected to Reduck to run reduck/banggood.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/get-product

### Is there a banggood.com API to get Banggood product?

You do not need one. "Get Banggood product" drives the real banggood.com pages in a browser, so it works whether or not banggood.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, price, stock, images, rating, options, ship_to, currency, delivery, shipping, variants, base_name, deal_type, warehouse, categories, list_price, product_id, sold_count, variant_id, warehouses, price_label, availability, review_count, stock_message, shipping_price, specifications, processing_time, discount_percent, list_price_label, rating_breakdown.

### Do I need to be logged in to banggood.com?

No. It only uses pages of banggood.com that are reachable without signing in.

### Does it change anything on banggood.com, or only read data?

It only reads. It looks things up on banggood.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/banggood.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/banggood.com/get-product
