# Get Zalando product

Automatically get Zalando product on zalando.fr. Get one product of the Zalando France store (zalando.fr) by its product id or its link: name, brand, color, category and breadcrumb, price and original price in euros, stock, images, the details of the page by section (material and care, details, size and fit), and every size with its size id (offerId), EAN barcodes, availability, stock level, price, seller and number of sellers. Also what the page holds of its reviews: average rating, number of ratings and how many of each star, number of written reviews, and the 10 newest reviews. Other colors of the product are listed with their product ids. The size id is what Add a product to the Zalando cart takes; when offerCount is more than 1, Get Zalando product offers lists the other sellers. For every review, sorted or filtered by stars, use Get Zalando product reviews. A product id that the store does not have fails with a message that says so.

- Site: zalando.fr
- Address: `reduck/zalando.fr/get-product`
- Updated: 2026-11-28 (v6)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/zalando.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/zalando.fr/get-product
```

## Input

- `product` (string, required): The Zalando product id (such as VE121C21O-O11, from Search Zalando products) or a zalando.fr product link.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `color` (string | null, required)
- `price` (number | null, required): The price now, in currency.
- `images` (array, required)
- `inStock` (boolean | null, required)
- `reviews` (array, required): The newest written reviews the product page shows, up to 10, newest first. Get Zalando product reviews gives them all, sorted or filtered by stars, with their translation and more details.
- `category` (string | null, required)
- `currency` (string | null, required): The currency of the prices, as the site gives it.
- `variants` (array, required)
- `productId` (string, required)
- `attributes` (array, required): The details the page lists.
- `breadcrumb` (array, required): The categories of the product, from the top, as the page shows them.
- `otherColors` (array, required)
- `ratingCount` (integer | null, required): How many customers rated the product, with or without a written review. Null on a store that shows no rating (zalando.de).
- `reviewCount` (integer | null, required): How many written reviews the product has, fewer than its ratings. Null on a store that shows no rating (zalando.de).
- `averageRating` (number | null, required): The average star rating, out of 5. Null when nobody rated the product, and on a store that shows no rating (zalando.de).
- `originalPrice` (number | null, required): The price before the discount, in currency, when the product is discounted.
- `ratingDistribution` (object | null, required): How many ratings each star count has, from "1" to "5". Null when nobody rated the product, and on a store that shows no rating (zalando.de).

## FAQ

### What does "Get Zalando product" do?

Get one product of the Zalando France store (zalando.fr) by its product id or its link: name, brand, color, category and breadcrumb, price and original price in euros, stock, images, the details of the page by section (material and care, details, size and fit), and every size with its size id (offerId), EAN barcodes, availability, stock level, price, seller and number of sellers. Also what the page holds of its reviews: average rating, number of ratings and how many of each star, number of written reviews, and the 10 newest reviews. Other colors of the product are listed with their product ids. The size id is what Add a product to the Zalando cart takes; when offerCount is more than 1, Get Zalando product offers lists the other sellers. For every review, sorted or filtered by stars, use Get Zalando product reviews. A product id that the store does not have fails with a message that says so.

### How do I automatically get Zalando product on zalando.fr?

Ask an AI agent connected to Reduck to run reduck/zalando.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.fr/get-product

### Is there a zalando.fr API to get Zalando product?

You do not need one. "Get Zalando product" drives the real zalando.fr pages in a browser, so it works whether or not zalando.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, color, price, images, inStock, reviews, category, currency, variants, productId, attributes, breadcrumb, otherColors, ratingCount, reviewCount, averageRating, originalPrice, ratingDistribution.

### Do I need to be logged in to zalando.fr?

No. It only uses pages of zalando.fr that are reachable without signing in.

### Does it change anything on zalando.fr, or only read data?

It only reads. It looks things up on zalando.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/zalando.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/zalando.fr/get-product
