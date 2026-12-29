# Get American Eagle product

Automatically get American Eagle product on ae.com. Read one American Eagle or Aerie product page (ae.com) from its link or its product id (as Search American Eagle products returns them; an id is one color of a style): name, brand, price with the struck-through price, images, color and the other colors with their ids, every size with its price and whether it is available, rating, review count, rating breakdown and the first reviews, badges, description, details, materials and fit, breadcrumb, the Standard delivery rates by order amount, and availability (the page's pickup line, in the US store). shipping_price is null, as the delivery price depends on the order amount. country sets the ship-to country as the site's own picker does, with the price in the currency of that store: US by default, Canada, Mexico, or a country of the international store. A country that American Eagle serves from another site is refused with that site's link. An unknown product id is refused.

- Site: ae.com
- Address: `reduck/ae.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ae.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ae.com/get-product
```

## Input

- `id` (string, optional): The product id, e.g. 0437_6573_482. Used when no url is given.
- `url` (string, optional): The product page link on ae.com.
- `country` (string, optional): Ship-to country code, e.g. CA. Default: the store of the link, else US.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional): What to do to pay less than price, in the page's words, e.g. "Buy 10 for $38 (Save $51)". Null when the page shows no such offer.
- `images` (array, optional)
- `rating` (number | null, optional)
- `details` (array, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The Standard delivery rates by order amount, as the page's shipping panel lists them. Null when it lists none by order amount.
- `ships_to` (string | null, optional)
- `condition` (string | null, optional): Null: the site states no condition.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `promotions` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The page's pickup line. Null when the page shows none, as outside the US store.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): Null: the delivery price depends on the order amount; delivery gives the rates.
- `rating_breakdown` (array, optional)
- `marketing_message` (string | null, optional)
- `recommended_count` (integer | null, optional)

## FAQ

### What does "Get American Eagle product" do?

Read one American Eagle or Aerie product page (ae.com) from its link or its product id (as Search American Eagle products returns them; an id is one color of a style): name, brand, price with the struck-through price, images, color and the other colors with their ids, every size with its price and whether it is available, rating, review count, rating breakdown and the first reviews, badges, description, details, materials and fit, breadcrumb, the Standard delivery rates by order amount, and availability (the page's pickup line, in the US store). shipping_price is null, as the delivery price depends on the order amount. country sets the ship-to country as the site's own picker does, with the price in the currency of that store: US by default, Canada, Mexico, or a country of the international store. A country that American Eagle serves from another site is refused with that site's link. An unknown product id is refused.

### How do I automatically get American Eagle product on ae.com?

Ask an AI agent connected to Reduck to run reduck/ae.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ae.com/get-product

### Is there a ae.com API to get American Eagle product?

You do not need one. "Get American Eagle product" drives the real ae.com pages in a browser, so it works whether or not ae.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, coupon, images, rating, details, reviews, currency, delivery, ships_to, condition, breadcrumb, list_price, promotions, description, availability, review_count, shipping_price, rating_breakdown, marketing_message, recommended_count.

### Do I need to be logged in to ae.com?

No. It only uses pages of ae.com that are reachable without signing in.

### Does it change anything on ae.com, or only read data?

It only reads. It looks things up on ae.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ae.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ae.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ae.com/get-product
