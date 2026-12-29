# Get Academy product

Automatically get Academy product on academy.com. Get an Academy Sports + Outdoors product: price, rating, description, specifications and the stock of each variant.

- Site: academy.com
- Address: `reduck/academy.com/get-product`
- Updated: 2026-12-28 (v11)
- Author: Reduck AI (reduck)

## About

Use it to check the price or stock of a product. Give it the product link or the product name in its link. Each variant (color, size) comes with its price, regular price and online stock. An unknown product fails with an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/academy.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/academy.com/get-product
```

## Input

- `product` (string, required): An academy.com product link (/p/..., with ?sku= to read that variant) or the product name in it (for example yeti-duracoat-rambler-20-oz-tumbler, the id Search Academy products returns).
- `zipCode` (string, optional): US ZIP code to deliver to, as the page's Delivery Location takes it (for example 77002). Default 77449, in Katy, Texas, where Academy is based.

## Output

- `id` (string, required): The product's name in its link.
- `url` (string, required)
- `name` (string, required)
- `images` (array, required): The pictures of the colour the page opens on, main one first.
- `currency` (string, required): The currency of price, as a code: USD.
- `variants` (array, required)
- `part_number` (string, required): The site's product number, as Get Academy product reviews takes it.
- `sku` (string | null, optional): The variant the page opens on, which price, coupon, images, availability and delivery describe: one of the sku of variants.
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows for the variant it opens on, in US dollars. For a variant marked "Our Price in Cart", the price the page crosses out.
- `coupon` (string | null, optional): What to do to pay less than price, in the page's words: "Our Price in Cart" (the variant costs less once in the cart), a promotion, the offer of the store's credit card. Several are separated by semicolons. Null when the page shows none.
- `rating` (number | null, optional): Average stars out of 5.
- `savings` (string | null, optional): What price saves on list_price, as the page writes it (SAVE $30.00 (30%)).
- `delivery` (string | null, optional): The shipping estimate of the page's shipping option (Shipping Dec. 28-Dec. 29). Null when the item cannot ship or the site gave no estimate.
- `features` (array, optional)
- `ships_to` (string | null, optional): The ZIP code the page delivers to.
- `condition` (string | null, optional): Null: Academy sells new items and shows no condition.
- `price_max` (number | null, optional)
- `price_min` (number | null, optional): Lowest price of the variants.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The regular price the page crosses out beside price. Null when it shows none.
- `description` (string | null, optional)
- `availability` (string | null, optional): The online stock line of the variant the page opens on, in the site's words (In Stock Online, Out Of Stock), else its store pickup line.
- `review_count` (integer | null, optional)
- `price_in_cart` (number | null, optional): For a variant marked "Our Price in Cart", the lower price the site's data gives for it, which the page does not show. Null otherwise.
- `promo_message` (string | null, optional)
- `shipping_price` (number | null, optional): In US dollars: 0 when the site marks the item free to ship. Null when it shows no price.
- `specifications` (array, optional)
- `same_day_delivery` (boolean | null, optional): Whether the page offers same day delivery of the variant to ships_to. Null when the site did not say.

## FAQ

### What does "Get Academy product" do?

Read one Academy Sports + Outdoors product page from its link or the product name in its link: part number, name, brand, breadcrumb, the price the page shows in US dollars with the regular price and savings, what to do to pay less (a lower price in the cart, a promotion, the store credit card's offer), rating and review count, description, features, specifications, shipping estimate and same day delivery for a US ZIP code, and every variant (color, size, volume) with its sku, price, regular price, savings, image, badge and online stock (status and quantity, as the site states them). A link with ?sku= reads that variant. A product or ZIP code the site does not know fails with an error that says so.

### How do I automatically get Academy product on academy.com?

Ask an AI agent connected to Reduck to run reduck/academy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/get-product

### Is there a academy.com API to get Academy product?

You do not need one. "Get Academy product" drives the real academy.com pages in a browser, so it works whether or not academy.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, sku, url, name, brand, price, coupon, images, rating, savings, currency, delivery, features, ships_to, variants, condition, price_max, price_min, breadcrumb, list_price, description, part_number, availability, review_count, price_in_cart, promo_message, shipping_price, specifications, same_day_delivery.

### Do I need to be logged in to academy.com?

No. It only uses pages of academy.com that are reachable without signing in.

### Does it change anything on academy.com, or only read data?

It only reads. It looks things up on academy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/academy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/academy.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/academy.com/get-product
