# Get Barrabes product

Automatically get Barrabes product on barrabes.com. One product of barrabes.com from its URL or its id: name, brand, price and price before the discount, discount badge, coupon with its code and condition, currency, pictures, the stock line or the estimated delivery line, any free delivery offer, rating and review count with the reviews the page carries, the selected colour and the other colours, and each size with whether it can be chosen. A sold-out product has no price, and availability says so. Optional country (ISO code) sets the shipping country as the site's "Enviar a" picker does; ships_to names the country the page delivers to. A product that does not exist is refused.

- Site: barrabes.com
- Address: `reduck/barrabes.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/barrabes.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/barrabes.com/get-product
```

## Input

- `id` (string, optional): The product id (the number after product- in its URL), as search-products returns it. Used when url is not given.
- `url` (string, optional): The product's URL on barrabes.com (https://www.barrabes.com/<name>/product-<id>), as search-products returns it.
- `country` (string, optional): ISO country code of the shipping country (for example FR). The site offers about 60 countries. Default: the site's default, Spain.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What to do to pay less than price, and what it saves, in the page's words, for the selected size. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `reviews` (array, optional)
- `tax_label` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `discount_label` (string | null, optional)
- `shipping_offer` (string | null, optional): The free or reduced delivery offer the page shows under the price, in its words. Null when it shows none.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Barrabes product" do?

One product of barrabes.com from its URL or its id: name, brand, price and price before the discount, discount badge, coupon with its code and condition, currency, pictures, the stock line or the estimated delivery line, any free delivery offer, rating and review count with the reviews the page carries, the selected colour and the other colours, and each size with whether it can be chosen. A sold-out product has no price, and availability says so. Optional country (ISO code) sets the shipping country as the site's "Enviar a" picker does; ships_to names the country the page delivers to. A product that does not exist is refused.

### How do I automatically get Barrabes product on barrabes.com?

Ask an AI agent connected to Reduck to run reduck/barrabes.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barrabes.com/get-product

### Is there a barrabes.com API to get Barrabes product?

You do not need one. "Get Barrabes product" drives the real barrabes.com pages in a browser, so it works whether or not barrabes.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, size, brand, color, price, sizes, colors, coupon, images, rating, reviews, currency, delivery, ships_to, condition, tax_label, categories, list_price, price_text, description, availability, review_count, discount_label, shipping_offer, shipping_price, list_price_text.

### Do I need to be logged in to barrabes.com?

No. It only uses pages of barrabes.com that are reachable without signing in.

### Does it change anything on barrabes.com, or only read data?

It only reads. It looks things up on barrabes.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/barrabes.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/barrabes.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/barrabes.com/get-product
