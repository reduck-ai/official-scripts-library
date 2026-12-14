# Get Cider product

Automatically get Cider product on shopcider.com. Read one product of the Cider store (shopcider.com) from its product page link: name, description, price range, tags, attributes, and every colour with its price, price before a reduction, offer price, images, attributes and every size with its id, stock, sold-out and pre-order date; plus the rating, the number of reviews, the share of each star and the first 10 reviews the page shows (rating, text, date, colour and size, fit). In the language and currency the site gives this browser. A link Cider does not know gives an error that says so.

- Site: shopcider.com
- Address: `reduck/shopcider.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/shopcider.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/shopcider.com/get-product
```

## Input

- `product` (string, required): Link of a Cider product page (https://www.shopcider.com/goods/<name>-<id>), such as the url of List Cider deals or Search Cider products.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `tags` (array, required)
- `colors` (array, required)
- `rating` (number | null, required): Average rating out of 5.
- `reviews` (array, required): The reviews the page shows (the first 10).
- `currency` (string | null, required)
- `productId` (string, required)
- `attributes` (array, required): Attributes of the product, as the page writes them (composition, fit...).
- `priceRange` (string | null, required): Price range of the colours, as the page writes it.
- `description` (string | null, required)
- `reviewCount` (integer | null, required)
- `ratingDistribution` (array, required)

## FAQ

### What does "Get Cider product" do?

Read one product of the Cider store (shopcider.com) from its product page link: name, description, price range, tags, attributes, and every colour with its price, price before a reduction, offer price, images, attributes and every size with its id, stock, sold-out and pre-order date; plus the rating, the number of reviews, the share of each star and the first 10 reviews the page shows (rating, text, date, colour and size, fit). In the language and currency the site gives this browser. A link Cider does not know gives an error that says so.

### How do I automatically get Cider product on shopcider.com?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/get-product

### Is there a shopcider.com API to get Cider product?

You do not need one. "Get Cider product" drives the real shopcider.com pages in a browser, so it works whether or not shopcider.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, tags, colors, rating, reviews, currency, productId, attributes, priceRange, description, reviewCount, ratingDistribution.

### Do I need to be logged in to shopcider.com?

No. It only uses pages of shopcider.com that are reachable without signing in.

### Does it change anything on shopcider.com, or only read data?

It only reads. It looks things up on shopcider.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/shopcider.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/shopcider.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/shopcider.com/get-product
