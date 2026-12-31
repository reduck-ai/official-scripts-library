# Get Brooks Brothers product

Automatically get Brooks Brothers product on brooksbrothers.com. Get one product of Brooks Brothers (brooksbrothers.com, US clothing store) from its link or its item number (MG04239): name, price in US dollars, the struck-through price, the promotion that price does not include (coupon), the price with the store's credit card, badges, pictures, stock line, delivery line, shipping and returns policy, description, details and care, monogramming, rating, rating breakdown and the latest reviews of the page. options lists every fit, color and size with its link and whether it is sold: open the link of a size to get its stock line and its sku. The store shows a stock line only once every option is chosen; before, availability is the delivery line. zipCode looks for the stores near a US ZIP code that have the chosen size for pickup, and gives them in pickup_stores with their stock; it changes no price or delivery line, as the store promises the same delivery to the whole country. shipping_price is null, except for a size made on demand, which has a fee. The store has no choice of country: other countries have their own sites. A product the store no longer sells is refused.

- Site: brooksbrothers.com
- Address: `reduck/brooksbrothers.com/get-product`
- Updated: 2026-12-30 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brooksbrothers.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brooksbrothers.com/get-product
```

## Input

- `product` (string, required): Product link, as Search Brooks Brothers products gives it, or item number (MG04239). A link can choose a color and a size: options gives the link of each.
- `zipCode` (string, optional): US ZIP code to look for stores that have the chosen size for pickup, as the page's In-Store Pickup finder does. It needs a link with a color and a size: without them pickup_stores is null. It changes no price or delivery line.
- `pickup_radius` (integer, optional): Distance from zipCode to look for stores in, in miles.

## Output

- `id` (string, required): Item number of the product.
- `sku` (string | null, required): The number of the chosen variant. Null until every option is chosen.
- `url` (string, required): The page that was read.
- `name` (string, required)
- `price` (number | null, required): The price to pay without the coupon, in currency. When the colors have different prices, the first of the range that the page shows. Null when the page shows no price.
- `badges` (array, required): The labels of the product, for example "Clearance" or "Monogram Best Seller".
- `coupon` (string | null, required): The promotion that price does not include, with its condition in brackets, in the page's words, for example "Extra 10% off! (Offer applied at checkout)". Null when the page shows none.
- `images` (array, required): The pictures of the chosen color, main one first.
- `pickup` (string | null, required): The page's line on free store pickup.
- `rating` (number | null, required): Average rating out of 5, with one decimal as the page writes it. Null when no one rated it, or when the ratings did not load.
- `details` (array, required): Collar, cuff, fabric, care and other lines.
- `options` (array, required): The choices of the page: fit, color, size, chest, length and others. A fit can be a product of its own.
- `reviews` (array | null, required): The latest reviews that the page shows first, up to 8. Null when they did not load.
- `currency` (string | null, required): ISO 4217 code of the prices. Null when price is null.
- `delivery` (string | null, required): The delivery line of the page, the same for the whole country, or the one of a size made on demand.
- `features` (array, required): The features that the page marks with an icon, for example "Non-Iron".
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): Null: the store states no condition.
- `price_max` (number | null, required): The end of the price range, when the colors have different prices. Null when there is one price.
- `card_price` (number | null, required): What the page says the product costs with the store's credit card, once approved. Null when it says nothing.
- `final_sale` (string | null, required): The page's final sale line. Null when it shows none.
- `list_price` (number | null, required): The price struck through beside price. Null when the page strikes none, as with a price range.
- `price_text` (string | null, required): The price as the page writes it, the struck-through price included.
- `breadcrumbs` (array, required)
- `description` (string | null, required)
- `availability` (string | null, required): The stock line of the chosen variant ("In Stock", "This item is currently not available"). The store shows it once every option is chosen: before, it is the delivery line.
- `monogramming` (string | null, required): The monogramming option with its cost. Null when the page offers none.
- `review_count` (integer | null, required): The number of ratings. Null when there is none.
- `in_stock_line` (string | null, required): The stock line alone. Null until every option is chosen.
- `pickup_stores` (array | null, required): The stores near zipCode with their stock of the chosen variant. Empty when there is no store within pickup_radius. Null without zipCode or without a chosen variant.
- `shipping_price` (number | null, required): The fee that the page gives for a size made on demand. Null otherwise: the page gives no delivery price.
- `card_price_text` (string | null, required)
- `rating_breakdown` (array | null, required): Empty when no one rated it. Null when the reviews did not load.
- `shipping_and_returns` (string | null, required)

## FAQ

### What does "Get Brooks Brothers product" do?

Get one product of Brooks Brothers (brooksbrothers.com, US clothing store) from its link or its item number (MG04239): name, price in US dollars, the struck-through price, the promotion that price does not include (coupon), the price with the store's credit card, badges, pictures, stock line, delivery line, shipping and returns policy, description, details and care, monogramming, rating, rating breakdown and the latest reviews of the page. options lists every fit, color and size with its link and whether it is sold: open the link of a size to get its stock line and its sku. The store shows a stock line only once every option is chosen; before, availability is the delivery line. zipCode looks for the stores near a US ZIP code that have the chosen size for pickup, and gives them in pickup_stores with their stock; it changes no price or delivery line, as the store promises the same delivery to the whole country. shipping_price is null, except for a size made on demand, which has a fee. The store has no choice of country: other countries have their own sites. A product the store no longer sells is refused.

### How do I automatically get Brooks Brothers product on brooksbrothers.com?

Ask an AI agent connected to Reduck to run reduck/brooksbrothers.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksbrothers.com/get-product

### Is there a brooksbrothers.com API to get Brooks Brothers product?

You do not need one. "Get Brooks Brothers product" drives the real brooksbrothers.com pages in a browser, so it works whether or not brooksbrothers.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode, pickup_radius.

### What does it return?

It returns id, sku, url, name, price, badges, coupon, images, pickup, rating, details, options, reviews, currency, delivery, features, ships_to, condition, price_max, card_price, final_sale, list_price, price_text, breadcrumbs, description, availability, monogramming, review_count, in_stock_line, pickup_stores, shipping_price, card_price_text, rating_breakdown, shipping_and_returns.

### Do I need to be logged in to brooksbrothers.com?

No. It only uses pages of brooksbrothers.com that are reachable without signing in.

### Does it change anything on brooksbrothers.com, or only read data?

It only reads. It looks things up on brooksbrothers.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brooksbrothers.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksbrothers.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brooksbrothers.com/get-product
