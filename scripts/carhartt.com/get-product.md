# Get Carhartt product

Automatically get Carhartt product on carhartt.com. Get one product of Carhartt.com (US store) from its link, its product id (product_id of Search Carhartt products, e.g. K87) or the code of one color and size (variant_code, e.g. K87-HX6XSREG). For a style, price is the first price of the page: the lowest one when colors or sizes have different prices, with the whole range in price_text. For a color and size, it is the price of that variant, and list_price is the original price struck beside it. Returns name, prices in US dollars, pictures of the color, badges, average rating, review and question counts, rating breakdown, description, materials and care, fit, every color, every variant with its price and whether it is in stock online, and the 10 most recent reviews. zipCode is the ZIP code of the page's Find In-Store box: with a color and size, stores gives the nearest Carhartt stores and their stock, availability says where it can be picked up, and ships_to repeats the ZIP code. The page shows no delivery line or shipping price, so delivery and shipping_price are null. availability is "Out of stock" for a variant that is sold out online, and null when the page shows no stock line. An unknown product fails with cause "not_found". When Carhartt refuses the browser, the run fails with cause "blocked".

- Site: carhartt.com
- Address: `reduck/carhartt.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/carhartt.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/carhartt.com/get-product
```

## Input

- `product` (string, required): The link of a product page of carhartt.com, a style number (product_id of Search Carhartt products, e.g. "K87"), or the code of a color and size (variant_code, e.g. "K87-HX6XSREG").
- `zipCode` (string, optional): A US ZIP code, as the page's Find In-Store box takes it, to get the stock of the nearest Carhartt stores. The site answers for a color and size only: for a style, it changes nothing and stores is null.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the variant, or the first price of the page of a style: the lowest one of its range.
- `coupon` (string | null, required): Null: the page shows no coupon.
- `images` (array, required): The pictures of the page's gallery, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated the product.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `ships_to` (string | null, required): The ZIP code of the page's Find In-Store box, which stores and availability are for. Null when none is set: the page names no delivery place.
- `variants` (array, required): Every color and size of the style.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The original price that the page strikes beside price. Null when it strikes none above price.
- `product_id` (string, required): The id of the style, as Search Carhartt products gives it.
- `availability` (string | null, required): With zipCode, the first store line that has the variant, for example "In Stock at Carhartt - Wicker Park". Else "Out of stock" when it is sold out online. Null when the page shows no stock line.
- `review_count` (integer | null, required)
- `style_number` (string, required): The STYLE # that the page shows, for example "K87" or, for a boot, "FX6393-M".
- `variant_code` (string | null, required): The color and size read. Null for a style, whose page selects none.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `fit` (string | null, optional)
- `size` (string | null, optional): The size of the variant read, with its length or width, for example "REG XS" or "L30 W52". Null for a style.
- `color` (string | null, optional): The color of the variant read. Null for a style.
- `badges` (array, optional): The badges on the picture, by the name the site gives them, for example "Most Popular" (drawn as BEST SELLER) or "25_Off".
- `colors` (array, optional)
- `stores` (array | null, optional): The nearest Carhartt stores that the Find In-Store box lists for the ZIP code. Empty when it finds none. Null without zipCode, or for a style.
- `reviews` (array | null, optional): The first 10 reviews of the page, most recent first. Null when they could not be read.
- `price_text` (string | null, optional): The whole price, for example "$11.99 — $24.99".
- `description` (string | null, optional): The description and the features, one per line.
- `question_count` (integer | null, optional)
- `list_price_text` (string | null, optional): The whole struck price, for example "$19.99 — $24.99". Null when the page strikes none.
- `rating_breakdown` (object | null, optional): The number of reviews for each number of stars, e.g. {"5_star": 3300}.
- `materials_and_care` (string | null, optional)

## FAQ

### What does "Get Carhartt product" do?

Get one product of Carhartt.com (US store) from its link, its product id (product_id of Search Carhartt products, e.g. K87) or the code of one color and size (variant_code, e.g. K87-HX6XSREG). For a style, price is the first price of the page: the lowest one when colors or sizes have different prices, with the whole range in price_text. For a color and size, it is the price of that variant, and list_price is the original price struck beside it. Returns name, prices in US dollars, pictures of the color, badges, average rating, review and question counts, rating breakdown, description, materials and care, fit, every color, every variant with its price and whether it is in stock online, and the 10 most recent reviews. zipCode is the ZIP code of the page's Find In-Store box: with a color and size, stores gives the nearest Carhartt stores and their stock, availability says where it can be picked up, and ships_to repeats the ZIP code. The page shows no delivery line or shipping price, so delivery and shipping_price are null. availability is "Out of stock" for a variant that is sold out online, and null when the page shows no stock line. An unknown product fails with cause "not_found". When Carhartt refuses the browser, the run fails with cause "blocked".

### How do I automatically get Carhartt product on carhartt.com?

Ask an AI agent connected to Reduck to run reduck/carhartt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carhartt.com/get-product

### Is there a carhartt.com API to get Carhartt product?

You do not need one. "Get Carhartt product" drives the real carhartt.com pages in a browser, so it works whether or not carhartt.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns fit, url, name, size, color, price, badges, colors, coupon, images, rating, stores, reviews, currency, delivery, ships_to, variants, condition, list_price, price_text, product_id, description, availability, review_count, style_number, variant_code, question_count, shipping_price, list_price_text, rating_breakdown, materials_and_care.

### Do I need to be logged in to carhartt.com?

No. It only uses pages of carhartt.com that are reachable without signing in.

### Does it change anything on carhartt.com, or only read data?

It only reads. It looks things up on carhartt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/carhartt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/carhartt.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/carhartt.com/get-product
