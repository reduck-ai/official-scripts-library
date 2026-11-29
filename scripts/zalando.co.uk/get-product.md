# Get Zalando UK product

Automatically get Zalando UK product on zalando.co.uk. Get one product of the Zalando UK store (zalando.co.uk) by its product id or its link: name, brand, colour, category and breadcrumb, price and original price in pounds, stock, images, the details of the page by section (material and care, details, size and fit), and every size with its size id (offerId), EAN barcodes, availability, stock level, price, seller and number of sellers. Also what the page holds of its reviews: average rating, number of ratings and how many of each star, number of written reviews, and the 10 newest reviews. Other colours of the product are listed with their product ids. For every review, sorted or filtered by stars, use Get Zalando UK product reviews. A product id that the store does not have fails with a message that says so.

- Site: zalando.co.uk
- Address: `reduck/zalando.co.uk/get-product`
- Updated: 2026-11-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/zalando.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/zalando.co.uk/get-product
```

## Input

- `product` (string, required): The Zalando product id (such as VE121C21O-O11, from Search Zalando UK products) or a zalando.co.uk product link.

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

### What does "Get Zalando UK product" do?

Get one product of the Zalando UK store (zalando.co.uk) by its product id or its link: name, brand, colour, category and breadcrumb, price and original price in pounds, stock, images, the details of the page by section (material and care, details, size and fit), and every size with its size id (offerId), EAN barcodes, availability, stock level, price, seller and number of sellers. Also what the page holds of its reviews: average rating, number of ratings and how many of each star, number of written reviews, and the 10 newest reviews. Other colours of the product are listed with their product ids. For every review, sorted or filtered by stars, use Get Zalando UK product reviews. A product id that the store does not have fails with a message that says so.

### How do I automatically get Zalando UK product on zalando.co.uk?

Ask an AI agent connected to Reduck to run reduck/zalando.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.co.uk/get-product

### Is there a zalando.co.uk API to get Zalando UK product?

You do not need one. "Get Zalando UK product" drives the real zalando.co.uk pages in a browser, so it works whether or not zalando.co.uk offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, brand, color, price, images, inStock, reviews, category, currency, variants, productId, attributes, breadcrumb, otherColors, ratingCount, reviewCount, averageRating, originalPrice, ratingDistribution.

### Do I need to be logged in to zalando.co.uk?

No. It only uses pages of zalando.co.uk that are reachable without signing in.

### Does it change anything on zalando.co.uk, or only read data?

It only reads. It looks things up on zalando.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/zalando.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/zalando.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/zalando.co.uk/get-product
