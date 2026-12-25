# Get Boost Mobile product

Automatically get Boost Mobile product on boostmobile.com. Read one product of Boost Mobile's shop (a phone, tablet or watch) from its URL or its id, the name in its URL such as iphone-17. Returns its name, brand, condition, price and the price before a deal when the page strikes one, in USD, the deals the page offers with their terms (a deal price can require a given plan), its stock or delivery line, the delivery price, the stock status of each SKU, rating, review count, star breakdown and the first reviews the page shows, pictures, spec rows, description, breadcrumb, the colour and storage options and every variation. A sold-out product comes back as Out Of Stock, with no price when its page shows none. A URL that is not a product page fails with an error that names search-products.

- Site: boostmobile.com
- Address: `reduck/boostmobile.com/get-product`
- Updated: 2026-12-24 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boostmobile.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/get-product
```

## Input

- `id` (string, optional): The name of the product in its URL, for example iphone-17 or galaxy-a15-5g-001702. Give url or id.
- `url` (string, optional): The product page, for example https://www.boostmobile.com/shop/iphone-17.html, as search-products returns it. Give url or id.

## Output

- `id` (string, required): The name of the product in its URL.
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): The price the page shows first, in currency: the deal price when the page offers one. Null when a sold-out product shows none.
- `images` (array, required): The pictures of the selected options first.
- `options` (array, required)
- `reviews` (array, required): The first 8 reviews of the page's reviews panel, in its order (highest rating first). get-product-reviews reads them all.
- `currency` (string | null, required)
- `requested` (string, required): The url or id the caller passed.
- `variations` (array, required)
- `sku` (string | null, optional): Boost's product number, as the page gives it.
- `skus` (array, optional)
- `brand` (string | null, optional)
- `deals` (array, optional): The offers of the page other than paying the full price, each with its terms.
- `rating` (number | null, optional): Average stars out of 5, rounded to one decimal as the page shows it.
- `delivery` (string | null, optional): The delivery line of the page; null when it shows none.
- `ships_to` (string | null, optional): Null: the shop names no place, its delivery is one promise for the United States.
- `condition` (string | null, optional): Renewed for a used phone, as its name says; null when the page shows none.
- `image_url` (string | null, optional)
- `attributes` (object, optional): The spec rows of the page, name to value.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck price, in currency; null when the page shows one price.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The page's stock line (Out Of Stock, a pre-order date), else its delivery line; null when the page shows neither. stock_status gives the state in the page's data.
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional): The state in the page's data: InStock when one SKU is in stock, else the state it gives; null when it gives none.
- `shipping_price` (number | null, optional): 0 when the page says its delivery is free; null when the page shows no delivery price.
- `list_price_text` (string | null, optional)
- `rating_breakdown` (object | null, optional): Number of ratings per star, e.g. {"5_star": 114}.

## FAQ

### What does "Get Boost Mobile product" do?

Read one product of Boost Mobile's shop (a phone, tablet or watch) from its URL or its id, the name in its URL such as iphone-17. Returns its name, brand, condition, price and the price before a deal when the page strikes one, in USD, the deals the page offers with their terms (a deal price can require a given plan), its stock or delivery line, the delivery price, the stock status of each SKU, rating, review count, star breakdown and the first reviews the page shows, pictures, spec rows, description, breadcrumb, the colour and storage options and every variation. A sold-out product comes back as Out Of Stock, with no price when its page shows none. A URL that is not a product page fails with an error that names search-products.

### How do I automatically get Boost Mobile product on boostmobile.com?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/get-product

### Is there a boostmobile.com API to get Boost Mobile product?

You do not need one. "Get Boost Mobile product" drives the real boostmobile.com pages in a browser, so it works whether or not boostmobile.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, sku, url, name, skus, brand, deals, price, images, rating, options, reviews, currency, delivery, ships_to, condition, image_url, requested, attributes, breadcrumb, list_price, price_text, variations, description, availability, review_count, stock_status, shipping_price, list_price_text, rating_breakdown.

### Do I need to be logged in to boostmobile.com?

No. It only uses pages of boostmobile.com that are reachable without signing in.

### Does it change anything on boostmobile.com, or only read data?

It only reads. It looks things up on boostmobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boostmobile.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boostmobile.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boostmobile.com/get-product
