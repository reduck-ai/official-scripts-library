# Get Best Buy product

Automatically get Best Buy product on bestbuy.com. Get one Best Buy (US) product in full: price, savings, specifications, rating, delivery options and other offers.

- Site: bestbuy.com
- Address: `reduck/bestbuy.com/get-product`
- Updated: 2026-12-28 (v14)
- Author: Reduck AI (reduck)

## About

Give it the product's SKU. Besides the main offer, you get the other offers of the same product from other sellers or in other conditions, which can be cheaper. Delivery dates are for the US ZIP code you choose. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bestbuy.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bestbuy.com/get-product
```

## Input

- `sku` (string, required): Best Buy SKU (the number after /sku/ in a product link, or the sku of Search Best Buy products), or a bestbuy.com product link that holds one.
- `zipCode` (string, optional): US ZIP code the shipping options and dates are for.

## Output

- `sku` (string, required)
- `url` (string, required): The product page of this SKU.
- `name` (string, required)
- `price` (number | null, required): Price in US dollars, before tax and shipping, without the coupon. Null when the product is inactive or Best Buy shows the price only in the cart (price_message).
- `coupon` (string | null, required): What the shopper must do to pay less than price, and what it saves, in the page's words: be a paying My Best Buy member ("My Best Buy\nPlus and Total members save $22."), or select a coupon on the page ("Save $20.00 with coupon\nSelect to apply"). With several, all of them, one after the other. An offer that lowers the price of another item, a gift and a utility company's rebate are not part of it. Null when the page shows none.
- `offers` (array, required): Every offer the page lists for this product, this SKU's included: other sellers and conditions, each its own SKU. Empty for an inactive product.
- `rating` (number | null, required): Average customer rating out of 5 that the page shows, Best Buy's own or one syndicated from another Best Buy site (rating_source). Null when the page says "Not yet reviewed".
- `seller` (string | null, required): "Best Buy", or the Marketplace seller's name. Null when the page names none (inactive product).
- `status` (string, required): active, or inactive for a product Best Buy no longer sells.
- `currency` (string | null, required): ISO 4217 code of the currency the page shows the prices in, such as USD.
- `ships_to` (string | null, required): The place the shipping line, price and stock are for, as Best Buy names it: the US ZIP code ("10001"), which is zipCode. Null when Best Buy answered nothing for it.
- `condition` (string | null, required): The condition of this SKU at price, in Best Buy's words, as the product name writes it: New, Refurbished Excellent, Refurbished Good.
- `availability` (string | null, required): Whether and when it can be had, in the page's words. Best Buy shows no stock line for the product itself, so it is the delivery line, the same text as delivery. Never a button's words: a sold-out product, whose page shows only a "Sold Out" button, gives null (button_state says SOLD_OUT). Null too for an inactive product.
- `review_count` (integer | null, required): The number of ratings that rating averages. Null when the page says "Not yet reviewed".
- `rating_source` (string | null, required): The other Best Buy site whose reviews rating and review_count come from, as the page names it ("30 reviews from bestbuy-ca"). Null for Best Buy's own reviews.
- `is_constrained_high_velocity` (boolean | null, required): Best Buy's flag for a product it sells by reservation. Its page, unless sold out, shows the notice "High Demand Product. This item is expected to sell out quickly." and can show no button to buy while button_state is ADD_TO_CART.
- `upc` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `images` (array, optional)
- `savings` (number | null, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional): The shipping line the page shows for zipCode, in its words: the price, then the delivery date on a second line ("Shipping – $5.49\nWed, Dec 9", "Shipping – FREE\nMon, Dec 14"), or "Shipping not available for this item" for a product sold by reservation that cannot ship. Store pickup, which depends on the store nearest the browser, is not part of it. Null when the page shows no shipping line (sold out, inactive) or Best Buy answered nothing for zipCode.
- `shipping` (object | null, optional): Shipping to zipCode. Null when Best Buy answered nothing for it.
- `image_url` (string | null, optional)
- `list_price` (number | null, optional): The price before a discount that the page strikes through beside price. Null when it strikes none.
- `description` (string | null, optional)
- `button_state` (string | null, optional): Best Buy's state of the add-to-cart button, e.g. ADD_TO_CART, SOLD_OUT, COMING_SOON.
- `price_message` (string | null, optional)
- `shipping_price` (number | null, optional): What shipping to zipCode adds to price, in US dollars, as the page's shipping line shows it (delivery): 0 when it says FREE. It is the shipping option the page shows, which is not always the first of shipping.options. Null when the page shows no shipping price: sold out, shipping not available, an inactive product, or no answer from Best Buy for zipCode.
- `specifications` (array, optional)
- `can_add_to_cart` (boolean, optional): True when Best Buy's button state is ADD_TO_CART. A product sold by reservation (is_constrained_high_velocity) can be true while its page shows no button to buy.
- `sold_by_best_buy` (boolean | null, optional)

## FAQ

### What does "Get Best Buy product" do?

Fetch one Best Buy (US) product page by SKU: name, link, main image and all images, brand, model, UPC, category, description, price, regular price, savings, condition, seller (Best Buy or the Marketplace seller's name), rating, review count, specifications, whether it can be added to the cart, the shipping line the page shows for a US ZIP code (its price and delivery date) with all the shipping options to that ZIP, and the other offers of the same product (other sellers and conditions, each with its own SKU, price and seller), which can be cheaper. A product Best Buy no longer sells comes back with status inactive and no price. An unknown SKU fails with an error that says so.

### How do I automatically get Best Buy product on bestbuy.com?

Ask an AI agent connected to Reduck to run reduck/bestbuy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.com/get-product

### Is there a bestbuy.com API to get Best Buy product?

You do not need one. "Get Best Buy product" drives the real bestbuy.com pages in a browser, so it works whether or not bestbuy.com offers an API for this.

### What information do I need to provide?

Required: sku. Optional: zipCode.

### What does it return?

It returns sku, upc, url, name, brand, model, price, coupon, images, offers, rating, seller, status, savings, category, currency, delivery, shipping, ships_to, condition, image_url, list_price, description, availability, button_state, review_count, price_message, rating_source, shipping_price, specifications, can_add_to_cart, sold_by_best_buy, is_constrained_high_velocity.

### Do I need to be logged in to bestbuy.com?

No. It only uses pages of bestbuy.com that are reachable without signing in.

### Does it change anything on bestbuy.com, or only read data?

It only reads. It looks things up on bestbuy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bestbuy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bestbuy.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bestbuy.com/get-product
