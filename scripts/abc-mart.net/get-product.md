# Get ABC-MART product

Automatically get ABC-MART product on abc-mart.net. Read one product page of ABC-MART (abc-mart.net), the Japanese shoe shop, from its URL or its id, as Search ABC-MART products returns them. Returns its name, brand, price in yen with tax, the price before the discount, discount label and badges, coupon when the page says a coupon takes the product, labels such as waterproof or excluded from coupons, points, gallery pictures, stock line, delivery line and shipping price, every size with its stock and dispatch date, the other colours with their id, specifications, description, size advice, gender, category path, rating, rating breakdown, review count and the newest reviews the page shows (up to 5). Coupons on a whole order, which the shop announces on its campaign pages only, are not on the product page and not returned. availability is the line of the size the id stands for when it can be ordered, else of the first size that can, else of the first size. ABC-MART shows reviews only on some brands, such as VANS, HAWKINS, Danner and ABC SELECT: rating is null elsewhere. Shipping is free on most products; an add-on product (あわせ買い対象商品) can only be bought with another one, so its shipping_price is null and purchase_note says so. The page names no delivery place, so ships_to is null. A product that no longer exists fails with cause "not_found". Links of its GRAND STAGE store are not taken. Texts are in Japanese.

- Site: abc-mart.net
- Address: `reduck/abc-mart.net/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abc-mart.net/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abc-mart.net/get-product
```

## Input

- `id` (string, optional): The product id, e.g. 4660910001013. Used when url is not given.
- `url` (string, optional): The product page URL, e.g. https://www.abc-mart.net/shop/g/g4660910001013/.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): In yen, tax included.
- `coupon` (string | null, required): The page's label for a coupon that takes this product, in the site's words, e.g. ￥500クーポン対象. price never includes it. Null when the page shows none; the label クーポン対象外 (no coupon takes this product) is in labels.
- `images` (array, required)
- `rating` (number | null, required): Out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no place.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `gender` (string | null, optional)
- `labels` (array, optional): The labels above the specifications, drawn as pictures, e.g. クーポン対象外, 防水, ABC-MART限定. A label is null when its picture is a new one whose words are not known.
- `points` (string | null, optional)
- `reviews` (array | null, optional): The newest reviews the page shows. Null when they did not load: reviews_error says why.
- `services` (array, optional): The labels under the price, e.g. free shipping, store pickup.
- `full_name` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `size_advice` (string | null, optional)
- `purchase_note` (string | null, optional)
- `reviews_error` (string | null, optional): Why the rating or the reviews could not be read, when they did not load.
- `discount_label` (string | null, optional)
- `specifications` (array, optional)
- `rating_breakdown` (array | null, optional)

## FAQ

### What does "Get ABC-MART product" do?

Read one product page of ABC-MART (abc-mart.net), the Japanese shoe shop, from its URL or its id, as Search ABC-MART products returns them. Returns its name, brand, price in yen with tax, the price before the discount, discount label and badges, coupon when the page says a coupon takes the product, labels such as waterproof or excluded from coupons, points, gallery pictures, stock line, delivery line and shipping price, every size with its stock and dispatch date, the other colours with their id, specifications, description, size advice, gender, category path, rating, rating breakdown, review count and the newest reviews the page shows (up to 5). Coupons on a whole order, which the shop announces on its campaign pages only, are not on the product page and not returned. availability is the line of the size the id stands for when it can be ordered, else of the first size that can, else of the first size. ABC-MART shows reviews only on some brands, such as VANS, HAWKINS, Danner and ABC SELECT: rating is null elsewhere. Shipping is free on most products; an add-on product (あわせ買い対象商品) can only be bought with another one, so its shipping_price is null and purchase_note says so. The page names no delivery place, so ships_to is null. A product that no longer exists fails with cause "not_found". Links of its GRAND STAGE store are not taken. Texts are in Japanese.

### How do I automatically get ABC-MART product on abc-mart.net?

Ask an AI agent connected to Reduck to run reduck/abc-mart.net/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abc-mart.net/get-product

### Is there a abc-mart.net API to get ABC-MART product?

You do not need one. "Get ABC-MART product" drives the real abc-mart.net pages in a browser, so it works whether or not abc-mart.net offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, coupon, gender, images, labels, points, rating, reviews, currency, delivery, services, ships_to, condition, full_name, categories, list_price, description, size_advice, availability, review_count, purchase_note, reviews_error, discount_label, shipping_price, specifications, rating_breakdown.

### Do I need to be logged in to abc-mart.net?

No. It only uses pages of abc-mart.net that are reachable without signing in.

### Does it change anything on abc-mart.net, or only read data?

It only reads. It looks things up on abc-mart.net and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abc-mart.net/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abc-mart.net/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abc-mart.net/get-product
