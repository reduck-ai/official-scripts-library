# Get Lands' End product

Automatically get Lands' End product on landsend.com. Get one Lands' End product with every color and size offer, its price, promotion price and stock.

- Site: landsend.com
- Address: `reduck/landsend.com/get-product`
- Updated: 2026-12-05 (v3)
- Author: Reduck AI (reduck)

## About

Give it a product number or a product page link. Use it to compare sizes and colors, or to get the offer id you need to add an item to the Lands' End cart. You get the name, brand, rating, price range in US dollars, category, details and, for each offer, its style, color, size, prices and stock. An unknown number fails with a clear message. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/landsend.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/landsend.com/get-product
```

## Input

- `product` (string, required): Product number (the digits after id_ in a product link, for example 367559) or the product link.

## Output

- `id` (string, required): Product number.
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): Lowest offer price in US dollars.
- `gender` (string | null, required)
- `images` (array, required): Empty: the script does not read the pictures.
- `rating` (number | null, required): Average customer rating out of 5.
- `details` (array, required)
- `currency` (string, required): The currency of price, as a code: USD.
- `variants` (array, required)
- `final_sale` (boolean | null, required)
- `price_high` (number | null, required): Highest offer price in US dollars.
- `breadcrumbs` (array, required)
- `review_count` (integer | null, required)

## FAQ

### What does "Get Lands' End product" do?

Get one Lands' End (landsend.com, US) product from its number or its product page link: number, link, name, brand, gender, rating out of 5 and review count, lowest and highest price in US dollars, final sale flag, category path, detail lines, and every offer (one color in one size and size range) with its offerId (the sku), style, color code, color, size range, size, price, regular price, price with the promotion code the site shows, stock and low stock flags. Pass offerId and the product number to Add a product to the Lands' End cart. An unknown number or a link that is not a Lands' End product page fails with a message that says so.

### How do I automatically get Lands' End product on landsend.com?

Ask an AI agent connected to Reduck to run reduck/landsend.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/landsend.com/get-product

### Is there a landsend.com API to get Lands' End product?

You do not need one. "Get Lands' End product" drives the real landsend.com pages in a browser, so it works whether or not landsend.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, gender, images, rating, details, currency, variants, final_sale, price_high, breadcrumbs, review_count.

### Do I need to be logged in to landsend.com?

No. It only uses pages of landsend.com that are reachable without signing in.

### Does it change anything on landsend.com, or only read data?

It only reads. It looks things up on landsend.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/landsend.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/landsend.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/landsend.com/get-product
