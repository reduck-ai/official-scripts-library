# Get Cider product reviews

Automatically get Cider product reviews on shopcider.com. Read the customer reviews of one product of the Cider store (shopcider.com) from its product page link, in the site's order, up to count reviews (30 by default): for each review its id, rating, text, date, reviewer (masked as the site shows it), colour and size bought, fit, helpful votes and photos or videos. Also gives the average rating, the number of reviews and the share of each star. complete is true when the list reached its end. In the language the site gives this browser. A product with no review gives an empty list. A link Cider does not know gives an error that says so.

- Site: shopcider.com
- Address: `reduck/shopcider.com/get-product-reviews`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shopcider.com/get-product-reviews`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shopcider.com/get-product-reviews
```

## Input

- `product` (string, required): Link of a Cider product page (https://www.shopcider.com/goods/<name>-<id>), as Search Cider products or Get Cider product give it.
- `count` (integer, optional): How many reviews to read, from the first. The site loads them a few at a time, so a large count takes longer.

## Output

- `rating` (number | null, required): Out of 5.
- `reviews` (array, required)
- `complete` (boolean, required): True when every review of the product was read; false when count stopped the list first.
- `productId` (string, required)
- `reviewCount` (integer | null, required)
- `ratingDistribution` (array, required)
- `url` (string, optional)

## FAQ

### What does "Get Cider product reviews" do?

Read the customer reviews of one product of the Cider store (shopcider.com) from its product page link, in the site's order, up to count reviews (30 by default): for each review its id, rating, text, date, reviewer (masked as the site shows it), colour and size bought, fit, helpful votes and photos or videos. Also gives the average rating, the number of reviews and the share of each star. complete is true when the list reached its end. In the language the site gives this browser. A product with no review gives an empty list. A link Cider does not know gives an error that says so.

### How do I automatically get Cider product reviews on shopcider.com?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/get-product-reviews

### Is there a shopcider.com API to get Cider product reviews?

You do not need one. "Get Cider product reviews" drives the real shopcider.com pages in a browser, so it works whether or not shopcider.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: count.

### What does it return?

It returns url, rating, reviews, complete, productId, reviewCount, ratingDistribution.

### Do I need to be logged in to shopcider.com?

No. It only uses pages of shopcider.com that are reachable without signing in.

### Does it change anything on shopcider.com, or only read data?

It only reads. It looks things up on shopcider.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/get-product-reviews, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/get-product-reviews

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shopcider.com/get-product-reviews
