# Get a Tira product

Automatically get a Tira product on tirabeauty.com. Get the full details of a Tira beauty product: price in rupees, discount, rating, stock and shades.

- Site: tirabeauty.com
- Address: `reduck/tirabeauty.com/get-product`
- Updated: 2026-12-02 (v3)
- Author: Reduck AI (reduck)

## About

Give it the product's link or slug from tirabeauty.com, the Indian beauty store. You get the brand, category, price and regular price, reviews, images, sizes, return policy and the other shades and sizes on the page. A product that the site does not know gives an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/tirabeauty.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/get-product
```

## Input

- `product` (string, required): The product slug (from search-products) or the link of its page on tirabeauty.com, e.g. "https://www.tirabeauty.com/product/<slug>".

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `slug` (string, required)
- `sizes` (array, required): The sizes the product has. Most products have one size, OS.
- `images` (array, required)
- `options` (array, required): The products the page offers as other shades or sizes of this one, this product included. Pass a slug to get-product.
- `in_stock` (boolean, required): Whether the site sells the product now.
- `attributes` (array, required): The product details the page lists, e.g. skin type or ingredients.
- `brand` (string | null, optional)
- `price` (number | null, optional): The current price in Indian rupees.
- `rating` (number | null, optional): The average rating out of 5, or null with no review.
- `seller` (string | null, optional): The seller the site names.
- `category` (string | null, optional): The category path the site gives, e.g. "Makeup > Lip > Liquid Lipstick".
- `currency` (string | null, optional)
- `discount` (string | null, optional): The discount the site shows, e.g. "33% OFF", or null.
- `offer_id` (string | null, optional): The offer the site sells the product under, as the cart shows it.
- `list_price` (number | null, optional): The regular price in Indian rupees.
- `returnable` (boolean | null, optional)
- `max_quantity` (integer | null, optional): The most of this product the site sells in one order.
- `rating_count` (integer | null, optional): The number of ratings.
- `review_count` (integer | null, optional): The number of written reviews.
- `seller_count` (integer | null, optional): The number of sellers the site shows for the product.
- `available_quantity` (integer | null, optional): The quantity the site has in stock.

## FAQ

### What does "Get a Tira product" do?

Get one Tira (tirabeauty.com, India) product from its slug or its page link: id, name, brand, category, price and regular price in Indian rupees, discount, rating, rating and review counts, images, stock, sizes, the most the site sells per order, offer id, seller, number of sellers, stock count, whether it can be returned, attributes, and the other shades and sizes the page offers, each with its slug. Tira shows one seller for each product. A slug the site does not know, or a link that is not a product page, gives an error that says so.

### How do I automatically get a Tira product on tirabeauty.com?

Ask an AI agent connected to Reduck to run reduck/tirabeauty.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/get-product

### Is there a tirabeauty.com API to get a Tira product?

You do not need one. "Get a Tira product" drives the real tirabeauty.com pages in a browser, so it works whether or not tirabeauty.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, slug, brand, price, sizes, images, rating, seller, options, category, currency, discount, in_stock, offer_id, attributes, list_price, returnable, max_quantity, rating_count, review_count, seller_count, available_quantity.

### Do I need to be logged in to tirabeauty.com?

No. It only uses pages of tirabeauty.com that are reachable without signing in.

### Does it change anything on tirabeauty.com, or only read data?

It only reads. It looks things up on tirabeauty.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/tirabeauty.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/tirabeauty.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/tirabeauty.com/get-product
