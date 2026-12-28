# Get DICK'S product

Automatically get DICK'S product on dickssportinggoods.com. Get the details of one DICK'S Sporting Goods product, with the price and stock of each color and size.

- Site: dickssportinggoods.com
- Address: `reduck/dickssportinggoods.com/get-product`
- Updated: 2026-12-27 (v12)
- Author: Reduck AI (reduck)

## About

Use it to check prices or stock before you buy. You get the name, brand, price range and regular price in US dollars, rating, reviews, description, highlights, specifications and each variant with its price, discount, image and online stock. Give the product's id or link. On a managed browser, set the country to US. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dickssportinggoods.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product
```

## Input

- `product` (string, required): The product id (for example 17YETARMBLR30WMGSODR, as Search DICK'S products returns it) or a www.dickssportinggoods.com product link (/p/...).
- `zipCode` (string, optional): US ZIP code that delivery is for, as the site's delivery location takes it. The site delivers in the US only. Without it, delivery and ships_to are null.

## Output

- `id` (string, required): The site's product id.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The lowest price the product sells for now, in US dollars (the site's lowest offer price across its variants), without the coupon. It is the first price of the search card. The product page can first show the price range of the colors at their regular price, and a lower sale price beside the swatch of each color on sale.
- `coupon` (string | null, required): What to do to pay less than price, in the page's words, with its condition ("Limited-Time Sale: Buy 2 for $40 on Select TaylorMade Distance + Golf Balls! Must Add 2 to Cart for Discount."). It is promotion when that line is a saving to unlock. Null when the page shows none, or when the site did not give its promotions to this run.
- `images` (array, required): The pictures of the page's gallery, main one first, for the color the page shows: the color of the link's color parameter, else the first color swatch.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated the product.
- `currency` (string, required): The currency of price, as a code: USD.
- `delivery` (string | null, required): The dates the site estimates for ground shipping to zipCode, as it sends them ("2026-12-18 to 2026-12-19", first and last day), for the color that images shows, in its first variant with online stock. For another color, pass the product link with its color parameter. Null without zipCode, when that color has no online stock, or when the site gives no date.
- `ships_to` (string | null, required): The place the page names for its delivery, in its words: "Ship to" and the ZIP code of zipCode. Null without zipCode.
- `variants` (array, required): Every variant of the product, as the site lists them. Two variants can share a color: the site sells both.
- `condition` (null, required): Always null: the site shows no condition for a product.
- `availability` (null, required): Always null. The product page refuses managed browsers, so the script reads the site's product data, which has no stock text. Stock is per variant: variants[].buyable and online_quantity.
- `review_count` (integer | null, required): The count of ratings that rating averages. Null when nobody rated the product.
- `shipping_price` (null, required): Always null: the site gives no delivery price before the cart.
- `brand` (string | null, optional)
- `clearance` (boolean, optional)
- `price_max` (number | null, optional): Highest price of the variants, in US dollars.
- `promotion` (string | null, optional): The promotion line under the product's name, in the page's words, also when it lowers no price ("Free Shipping Plus Free Returns on CALIA!"). Null when the page shows none, or when the site did not give its promotions to this run.
- `highlights` (array, optional)
- `list_price` (number | null, optional): Lowest regular price before a discount, in US dollars.
- `description` (string | null, optional): The product description as text.
- `product_type` (string | null, optional)
- `list_price_max` (number | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get DICK'S product" do?

Read one DICK'S Sporting Goods product from its product id or link: name, brand, link, price range and regular price in US dollars, the coupon (what to do to pay less, such as a multi-buy offer, in the page's words) and the promotion line of the page, the pictures of its gallery, rating and review count, description, highlights, specifications, and every variant (color, size) with its own sku, price, regular price, discount, image and the quantity the site can ship online. With a US ZIP code, also the dates the site estimates for ground shipping there, and that place as the page names it ("Ship to 10001"); the site delivers in the US only. A link with a color parameter gives the pictures and the dates of that color. The delivery price is always null: the site gives none before the cart. An id or link the site does not know fails with an error that says so.

### How do I automatically get DICK'S product on dickssportinggoods.com?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product

### Is there a dickssportinggoods.com API to get DICK'S product?

You do not need one. "Get DICK'S product" drives the real dickssportinggoods.com pages in a browser, so it works whether or not dickssportinggoods.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, price, coupon, images, rating, currency, delivery, ships_to, variants, clearance, condition, price_max, promotion, highlights, list_price, description, availability, product_type, review_count, list_price_max, shipping_price, specifications.

### Do I need to be logged in to dickssportinggoods.com?

No. It only uses pages of dickssportinggoods.com that are reachable without signing in.

### Does it change anything on dickssportinggoods.com, or only read data?

It only reads. It looks things up on dickssportinggoods.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dickssportinggoods.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dickssportinggoods.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dickssportinggoods.com/get-product
