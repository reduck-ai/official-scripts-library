# Get Aroma-Zone product

Automatically get Aroma-Zone product on aroma-zone.com. Read one product page of the French natural beauty and essential oils shop Aroma-Zone (aroma-zone.com), from its link or its product_id as Search Aroma-Zone products gives them. Returns its name, price, struck-through list_price and discount, unit price, every size with its own price and stock, gallery pictures, rating, review count, the latest reviews the page shows, delivery line, stock, labels, description and the text sections (properties, use, composition, precautions). price is the one of the size the page selects first. shipping_price is null: the page only gives a free delivery above an amount, in delivery. country sets the delivery country, as the shop's country picker does: prices, stock and the delivery line depend on it, and it takes no postcode. price is null when the shop does not sell the product there. coupon gives the promo code offer that the page shows, never taken off the price. A link to a product that no longer exists fails with a not_found error. Texts are in French.

- Site: aroma-zone.com
- Address: `reduck/aroma-zone.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aroma-zone.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aroma-zone.com/get-product
```

## Input

- `url` (string, required): The link of the product page, or its product_id, both as Search Aroma-Zone products returns them.
- `country` (string, optional): The delivery country, as a two-letter code of the shop's country picker (FR, BE, CH, GB). Prices, stock and delivery depend on it; GB prices are in pounds.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the size selected on the page. Null when the shop does not sell the product in the delivery country.
- `coupon` (string | null, required): The promo code offer of the strip at the top of the page, in its words. price does not include it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): For example "livraison gratuite dès 40 € en France métropolitaine (hors DOM-TOM)".
- `ships_to` (string | null, required): The delivery place in the page's words, for example "en France métropolitaine (hors DOM-TOM)".
- `condition` (string | null, required): Null: the shop states none.
- `list_price` (number | null, required): The price struck through beside price. Null when the page strikes none.
- `product_id` (string, required)
- `availability` (string | null, required): The page's sold-out line ("Produit en rupture de stock."), else its delivery line: the page shows no stock line for a product in stock.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page only gives a free delivery above an amount.
- `sku` (string | null, optional): The reference of the selected size.
- `size` (string | null, optional)
- `badges` (array, optional)
- `country` (string, optional)
- `reviews` (array, optional): The latest reviews that the page shows.
- `discount` (string | null, optional): For example "-30%".
- `in_stock` (boolean, optional): True when the page lets the shopper add the selected size to the cart.
- `sections` (array, optional): The texts of the page: properties, use, composition, precautions.
- `variants` (array, optional): Every size, each with its own price and stock.
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `properties` (array, optional)
- `unit_price` (string | null, optional)
- `commitments` (array, optional)
- `description` (string | null, optional)
- `country_notice` (string | null, optional): The page's words when the shop does not sell the product in the delivery country ("Indisponible pour ce pays de livraison"). Null when it does.
- `list_price_text` (string | null, optional)
- `reviews_summary` (string | null, optional)

## FAQ

### What does "Get Aroma-Zone product" do?

Read one product page of the French natural beauty and essential oils shop Aroma-Zone (aroma-zone.com), from its link or its product_id as Search Aroma-Zone products gives them. Returns its name, price, struck-through list_price and discount, unit price, every size with its own price and stock, gallery pictures, rating, review count, the latest reviews the page shows, delivery line, stock, labels, description and the text sections (properties, use, composition, precautions). price is the one of the size the page selects first. shipping_price is null: the page only gives a free delivery above an amount, in delivery. country sets the delivery country, as the shop's country picker does: prices, stock and the delivery line depend on it, and it takes no postcode. price is null when the shop does not sell the product there. coupon gives the promo code offer that the page shows, never taken off the price. A link to a product that no longer exists fails with a not_found error. Texts are in French.

### How do I automatically get Aroma-Zone product on aroma-zone.com?

Ask an AI agent connected to Reduck to run reduck/aroma-zone.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aroma-zone.com/get-product

### Is there a aroma-zone.com API to get Aroma-Zone product?

You do not need one. "Get Aroma-Zone product" drives the real aroma-zone.com pages in a browser, so it works whether or not aroma-zone.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns sku, url, name, size, price, badges, coupon, images, rating, country, reviews, currency, delivery, discount, in_stock, sections, ships_to, variants, condition, breadcrumb, list_price, price_text, product_id, properties, unit_price, commitments, description, availability, review_count, country_notice, shipping_price, list_price_text, reviews_summary.

### Do I need to be logged in to aroma-zone.com?

No. It only uses pages of aroma-zone.com that are reachable without signing in.

### Does it change anything on aroma-zone.com, or only read data?

It only reads. It looks things up on aroma-zone.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aroma-zone.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aroma-zone.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aroma-zone.com/get-product
