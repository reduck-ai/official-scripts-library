# Get Converse product

Automatically get Converse product on converse.com. Get one product of the US store of Converse (converse.com), from its link or its style number: name, price in US dollars and price before a discount, promotion line, coupon (what the shopper must do to pay less, such as the sign-up offer), pictures, rating and review count, colors with a link to each, widths, sizes in stock and sizes sold out, fit advice, description, features, badges and the reviews shown on its page. availability is the store's stock line, which it shows only when the color is sold out ("The product is sold out."); otherwise it is null and sizes lists the sizes in stock. The store shows no delivery line or delivery price with a product; announcements gives the lines of its top banner, such as "Free Shipping For Members". A product the store no longer sells is refused.

- Site: converse.com
- Address: `reduck/converse.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/converse.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/converse.com/get-product
```

## Input

- `product` (string, required): The link of a product page of converse.com, as Search Converse products gives it (its color is kept), or a style number such as 162050C.

## Output

- `id` (string, required): Style number of the page read.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay for the selected color.
- `images` (array, required)
- `rating` (number | null, required): Average out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `ships_to` (string | null, required): Null: the page names no delivery place. The store delivers in the United States.
- `condition` (string | null, required): Null: the store shows no condition.
- `availability` (string | null, required): The stock line of the selected color. Null when the page shows none: the color can then be bought in the sizes listed.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `color` (string | null, optional)
- `promo` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than price (sign up, type a code) and what it saves, in the page's words, with its condition, for example "Get 15% off your next purchase … when you sign up to get notified. Exclusions apply." price never includes it. Null when the page shows none: a discount already in price is in promo.
- `widths` (array, optional)
- `reviews` (array, optional): The reviews the product page shows.
- `features` (array, optional)
- `fit_note` (string | null, optional)
- `subtitle` (string | null, optional)
- `price_max` (number | null, optional): The higher end when the page shows a range. Null when it shows one price.
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `style_number` (string | null, optional): The SKU line of the page.
- `announcements` (array, optional): The lines of the store's top banner.
- `sizes_sold_out` (array, optional)
- `description_title` (string | null, optional)
- `short_description` (string | null, optional)

## FAQ

### What does "Get Converse product" do?

Get one product of the US store of Converse (converse.com), from its link or its style number: name, price in US dollars and price before a discount, promotion line, coupon (what the shopper must do to pay less, such as the sign-up offer), pictures, rating and review count, colors with a link to each, widths, sizes in stock and sizes sold out, fit advice, description, features, badges and the reviews shown on its page. availability is the store's stock line, which it shows only when the color is sold out ("The product is sold out."); otherwise it is null and sizes lists the sizes in stock. The store shows no delivery line or delivery price with a product; announcements gives the lines of its top banner, such as "Free Shipping For Members". A product the store no longer sells is refused.

### How do I automatically get Converse product on converse.com?

Ask an AI agent connected to Reduck to run reduck/converse.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/converse.com/get-product

### Is there a converse.com API to get Converse product?

You do not need one. "Get Converse product" drives the real converse.com pages in a browser, so it works whether or not converse.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, color, price, promo, sizes, badges, colors, coupon, images, rating, widths, reviews, currency, delivery, features, fit_note, ships_to, subtitle, condition, price_max, breadcrumb, highlights, list_price, price_text, description, availability, review_count, style_number, announcements, shipping_price, sizes_sold_out, description_title, short_description.

### Do I need to be logged in to converse.com?

No. It only uses pages of converse.com that are reachable without signing in.

### Does it change anything on converse.com, or only read data?

It only reads. It looks things up on converse.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/converse.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/converse.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/converse.com/get-product
