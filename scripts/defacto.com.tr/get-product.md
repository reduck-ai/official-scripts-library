# Get DeFacto Türkiye product

Automatically get DeFacto Türkiye product on defacto.com.tr. Read one product of defacto.com.tr from its URL or its id (the number at the end of its URL): name, the price to pay and the price before a discount in TRY as the page shows them, the campaign label, pictures, colour and the other colours with their links, sizes with their stock, product code, description, composition, breadcrumbs, the average rating, the rating count and the reviews the page shows, and the home delivery price and time of the page's delivery panel. A link to a product that no longer exists is refused.

- Site: defacto.com.tr
- Address: `reduck/defacto.com.tr/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/defacto.com.tr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/defacto.com.tr/get-product
```

## Input

- `id` (string, optional): The product's id, the number at the end of its URL (for example 3530385). Used when url is not given.
- `url` (string, optional): The product's URL on defacto.com.tr, as search-products gives it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `id` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words. Null: DeFacto's product page shows none.
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `campaign` (string | null, optional)
- `delivery` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `long_name` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `composition` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `product_code` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_text` (string | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get DeFacto Türkiye product" do?

Read one product of defacto.com.tr from its URL or its id (the number at the end of its URL): name, the price to pay and the price before a discount in TRY as the page shows them, the campaign label, pictures, colour and the other colours with their links, sizes with their stock, product code, description, composition, breadcrumbs, the average rating, the rating count and the reviews the page shows, and the home delivery price and time of the page's delivery panel. A link to a product that no longer exists is refused.

### How do I automatically get DeFacto Türkiye product on defacto.com.tr?

Ask an AI agent connected to Reduck to run reduck/defacto.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/defacto.com.tr/get-product

### Is there a defacto.com.tr API to get DeFacto Türkiye product?

You do not need one. "Get DeFacto Türkiye product" drives the real defacto.com.tr pages in a browser, so it works whether or not defacto.com.tr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, color, price, sizes, colors, coupon, images, rating, reviews, campaign, currency, delivery, in_stock, ships_to, condition, long_name, list_price, price_text, breadcrumbs, composition, description, availability, product_code, review_count, shipping_text, shipping_price, list_price_text.

### Do I need to be logged in to defacto.com.tr?

No. It only uses pages of defacto.com.tr that are reachable without signing in.

### Does it change anything on defacto.com.tr, or only read data?

It only reads. It looks things up on defacto.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/defacto.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/defacto.com.tr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/defacto.com.tr/get-product
