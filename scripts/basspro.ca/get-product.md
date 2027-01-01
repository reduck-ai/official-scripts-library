# Get Bass Pro Shops Canada product

Automatically get Bass Pro Shops Canada product on basspro.ca. Read one basspro.ca product page from its URL or its URL keyword (as search-products returns it): name, brand, SKU, price in Canadian dollars, the price before a discount when the page shows one, the offers to pay less (a member price, a multi-buy offer, a rebate with its form), pictures, rating and review count, the online stock status, the delivery line, the store availability line of the default store, breadcrumb, description, and the variants with their own SKU, name, price and stock. The variant read is the one the page selects first. The page names no delivery place: ships_to is null. A link that no longer leads to a product page fails with an error that says where it led.

- Site: basspro.ca
- Address: `reduck/basspro.ca/get-product`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/basspro.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/basspro.ca/get-product
```

## Input

- `url` (string, required): The product page link (https://www.basspro.ca/p/...) or its keyword, e.g. yeti-rambler-64-pitcher.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string, optional)
- `sku` (string | null, optional)
- `deal` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than the price, in the page's words: a member price, a multi-buy offer, a points offer or a rebate.
- `images` (array, optional)
- `rating` (number | null, optional)
- `web_id` (string | null, optional)
- `savings` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `promotion` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `offer_badge` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional)
- `offer_form_url` (string | null, optional)
- `shipping_price` (number | null, optional)
- `store_availability` (string | null, optional)

## FAQ

### What does "Get Bass Pro Shops Canada product" do?

Read one basspro.ca product page from its URL or its URL keyword (as search-products returns it): name, brand, SKU, price in Canadian dollars, the price before a discount when the page shows one, the offers to pay less (a member price, a multi-buy offer, a rebate with its form), pictures, rating and review count, the online stock status, the delivery line, the store availability line of the default store, breadcrumb, description, and the variants with their own SKU, name, price and stock. The variant read is the one the page selects first. The page names no delivery place: ships_to is null. A link that no longer leads to a product page fails with an error that says where it led.

### How do I automatically get Bass Pro Shops Canada product on basspro.ca?

Ask an AI agent connected to Reduck to run reduck/basspro.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/basspro.ca/get-product

### Is there a basspro.ca API to get Bass Pro Shops Canada product?

You do not need one. "Get Bass Pro Shops Canada product" drives the real basspro.ca pages in a browser, so it works whether or not basspro.ca offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, deal, name, brand, price, coupon, images, rating, web_id, savings, currency, delivery, ships_to, variants, condition, promotion, breadcrumb, list_price, price_text, description, offer_badge, availability, review_count, stock_status, offer_form_url, shipping_price, store_availability.

### Do I need to be logged in to basspro.ca?

No. It only uses pages of basspro.ca that are reachable without signing in.

### Does it change anything on basspro.ca, or only read data?

It only reads. It looks things up on basspro.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/basspro.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/basspro.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/basspro.ca/get-product
