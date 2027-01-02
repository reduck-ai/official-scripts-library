# Get Banggood product

Automatically get Banggood product on banggood.com. Read one Banggood product from its URL or its id, for the variant and warehouse the URL selects (its ID and cur_warehouse parameters) and the country it ships to (country, e.g. HU): name with the variant, URL, images, price without coupon, the price a new customer sees with the New User Bonus, every coupon and allowance with its terms, the price before discount, discount percent, currency, availability, the selected shipping option's price and delivery line, every shipping option with its cost and delivery estimate, the place it ships to, rating with review count and star breakdown, units sold, stock and processing time, ship-from warehouse and the warehouses offered, the option groups (e.g. Color) with each value and which is selected, every variant with the link that selects it, breadcrumb categories and the specification list. The page shows the price of the selected variant only: to get the price of another variant, run the script on that variant's link. Prices are in US dollars, unless the link names another currency (currency=EUR). An id Banggood does not have, or a country it does not ship to, is refused with an error. The written reviews are read by get-product-reviews.

- Site: banggood.com
- Address: `reduck/banggood.com/get-product`
- Updated: 2027-01-02 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/banggood.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/banggood.com/get-product
```

## Input

- `product` (string, required): The product's Banggood URL (…-p-<id>.html, as search-products or list_deals return it), or its numeric id.
- `country` (string, optional): The country to deliver to, as a two-letter code (HU, GB, US), as Banggood's "Ship to" picker sets it: the price, stock and shipping are for it. Omit for the country of the link, else the one Banggood picks from the browser's address; ships_to says which.

## Output

- `url` (string, required): The page read, with the variant (ID) and warehouse (cur_warehouse) it selects.
- `name` (string, required): The title the page shows, with the selected variant's option values at its end when the product has variants.
- `images` (array, required)
- `options` (array, required): The option groups (e.g. Color, Plug Type), each value with `selected` for the selected variant and `available` false when the page greys it out (not sold in that combination from this warehouse).
- `product_id` (string, required)
- `price` (number | null, optional): The price for the selected variant, from the selected warehouse, in `currency`, without the New User Bonus or another coupon: what a returning customer pays. It includes the VAT the page says it includes. For a new customer, the page shows `new_user_price` in its place. Null when the page has no price.
- `stock` (integer | null, optional): Units in stock that Banggood states.
- `coupon` (string | null, optional): Every coupon and allowance the page offers, in its words, with what each saves and its condition: the New User Bonus first, which gives `new_user_price`. The shopper collects them on the page. Null when it offers none.
- `rating` (number | null, optional): Average review score out of 5. Null when no one rated it.
- `coupons` (array, optional): The entries of the page's coupon and allowance panel.
- `ship_to` (string | null, optional): Country code the shipping options are for.
- `currency` (string | null, optional): The currency of every price, as a code (EUR, USD): the one the link names (currency=EUR), else US dollars.
- `delivery` (string | null, optional): The delivery lines of the selected shipping option, in the page's words: the cost, the destination and carrier, the delivery estimate, and the order value from which shipping is free. When Banggood does not ship the product to the country, the line that says so.
- `shipping` (array, optional): Every shipping option to `ship_to` from the selected warehouse. `price` is in `currency`, 0 when the page says free; `default` marks the one the page selects.
- `ships_to` (string | null, optional): The place the page names for its delivery line: the country, e.g. "Hungary", with the state before it where Banggood asks for one ("District of Columbia, United States"). Price, stock and shipping are for it.
- `variants` (array, optional): Every variant the page offers: its options and the link that selects it. The page gives no price for a variant that is not selected: run this script on its `url` to read its price.
- `base_name` (string | null, optional): The product's name without the variant's option values.
- `condition` (string | null, optional): Null: Banggood's page shows no condition. A refurbished product says so in its name.
- `deal_type` (string | null, optional): Banggood's own name for the promotion the price comes from, e.g. flashdeal.
- `warehouse` (string | null, optional): Warehouse code of this offer, e.g. CN, CZ (EU) or USA.
- `categories` (array, optional): The breadcrumb, from the top category down.
- `list_price` (number | null, optional): The struck-through price of this offer, in `currency`. Null when Banggood gives none.
- `sold_count` (integer | null, optional)
- `variant_id` (string | null, optional): Banggood's id of the selected variant (POA…), as in `variants`.
- `warehouses` (array, optional): Each warehouse the product ships from. Pass its code as cur_warehouse in the URL to read its offer.
- `price_label` (string | null, optional): `price` as the page writes it, e.g. "88,83€".
- `availability` (string | null, optional): The stock line of the selected variant at the selected warehouse, in the page's words, e.g. "In stock." or "Nachschub." (restock).
- `review_count` (integer | null, optional)
- `stock_message` (string | null, optional): As the page writes it, e.g. "In stock.".
- `new_user_price` (number | null, optional): The price the page shows a new customer, in `currency`, with the New User Bonus taken off. Null when the product has no such bonus.
- `shipping_price` (number | null, optional): The cost of the shipping option the page selects, to `ship_to`, in `currency`. 0 when the page says shipping is free.
- `specifications` (array, optional)
- `processing_time` (string | null, optional): e.g. "Ships in 24 hours".
- `discount_percent` (integer | null, optional): Banggood's discount in percent, shown as "-44%" beside the prices.
- `list_price_label` (string | null, optional): `list_price` as the page writes it, e.g. "157,31€".
- `rating_breakdown` (object | null, optional)
- `new_user_price_label` (string | null, optional): `new_user_price` as the page writes it, e.g. "US$33.99".

## FAQ

### What does "Get Banggood product" do?

Read one Banggood product from its URL or its id, for the variant and warehouse the URL selects (its ID and cur_warehouse parameters) and the country it ships to (country, e.g. HU): name with the variant, URL, images, price without coupon, the price a new customer sees with the New User Bonus, every coupon and allowance with its terms, the price before discount, discount percent, currency, availability, the selected shipping option's price and delivery line, every shipping option with its cost and delivery estimate, the place it ships to, rating with review count and star breakdown, units sold, stock and processing time, ship-from warehouse and the warehouses offered, the option groups (e.g. Color) with each value and which is selected, every variant with the link that selects it, breadcrumb categories and the specification list. The page shows the price of the selected variant only: to get the price of another variant, run the script on that variant's link. Prices are in US dollars, unless the link names another currency (currency=EUR). An id Banggood does not have, or a country it does not ship to, is refused with an error. The written reviews are read by get-product-reviews.

### How do I automatically get Banggood product on banggood.com?

Ask an AI agent connected to Reduck to run reduck/banggood.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/get-product

### Is there a banggood.com API to get Banggood product?

You do not need one. "Get Banggood product" drives the real banggood.com pages in a browser, so it works whether or not banggood.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns url, name, price, stock, coupon, images, rating, coupons, options, ship_to, currency, delivery, shipping, ships_to, variants, base_name, condition, deal_type, warehouse, categories, list_price, product_id, sold_count, variant_id, warehouses, price_label, availability, review_count, stock_message, new_user_price, shipping_price, specifications, processing_time, discount_percent, list_price_label, rating_breakdown, new_user_price_label.

### Do I need to be logged in to banggood.com?

No. It only uses pages of banggood.com that are reachable without signing in.

### Does it change anything on banggood.com, or only read data?

It only reads. It looks things up on banggood.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/banggood.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/banggood.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/banggood.com/get-product
