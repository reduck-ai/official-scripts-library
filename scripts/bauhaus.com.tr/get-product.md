# Get a Bauhaus Türkiye product

Automatically get a Bauhaus Türkiye product on bauhaus.com.tr. Reads one product of bauhaus.com.tr (Bauhaus Türkiye) from its page URL or its product code: name, brand, code, price, price before discount, discount, installment line, pictures, rating and review count, delivery line, stock line when the page shows one, breadcrumb and description. Prices are in Turkish lira for delivery in Türkiye: the site has no place picker. Throws when the product does not exist.

- Site: bauhaus.com.tr
- Address: `reduck/bauhaus.com.tr/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bauhaus.com.tr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bauhaus.com.tr/get-product
```

## Input

- `id` (string, optional): The product code (Ürün Kodu), e.g. 61623510, when the URL is not known.
- `url` (string, optional): A bauhaus.com.tr product URL, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `discount` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `availability` (string | null, optional)
- `installments` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get a Bauhaus Türkiye product" do?

Reads one product of bauhaus.com.tr (Bauhaus Türkiye) from its page URL or its product code: name, brand, code, price, price before discount, discount, installment line, pictures, rating and review count, delivery line, stock line when the page shows one, breadcrumb and description. Prices are in Turkish lira for delivery in Türkiye: the site has no place picker. Throws when the product does not exist.

### How do I automatically get a Bauhaus Türkiye product on bauhaus.com.tr?

Ask an AI agent connected to Reduck to run reduck/bauhaus.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.com.tr/get-product

### Is there a bauhaus.com.tr API to get a Bauhaus Türkiye product?

You do not need one. "Get a Bauhaus Türkiye product" drives the real bauhaus.com.tr pages in a browser, so it works whether or not bauhaus.com.tr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, coupon, images, rating, currency, delivery, discount, ships_to, condition, list_price, price_text, availability, installments, review_count, shipping_price, list_price_text.

### Do I need to be logged in to bauhaus.com.tr?

No. It only uses pages of bauhaus.com.tr that are reachable without signing in.

### Does it change anything on bauhaus.com.tr, or only read data?

It only reads. It looks things up on bauhaus.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bauhaus.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bauhaus.com.tr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bauhaus.com.tr/get-product
