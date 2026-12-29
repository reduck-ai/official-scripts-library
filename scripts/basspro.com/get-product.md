# Get Bass Pro Shops product

Automatically get Bass Pro Shops product on basspro.com. Read one basspro.com product page from its URL or its URL keyword (as search-products returns it): name, brand, SKU, price and currency (US dollars), the price before a discount when the page shows one, the offers to pay less (the CLUB card member price, a multi-buy offer, the CLUB points given on approval of the card, a rebate with its form), pictures, rating and review count, the online stock status, the delivery line ("Order by 4pm E.T. for Dec 23 delivery"), the store availability line of the default store, breadcrumb, description, and the variants with their own SKU, name, price and stock. The variant read is the one the page selects first. Bass Pro Shops delivers in the US only, with one delivery promise for the whole country: ships_to is null, as the page names no delivery place. A link that no longer leads to a product page fails with an error that says where it led.

- Site: basspro.com
- Address: `reduck/basspro.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/basspro.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/basspro.com/get-product
```

## Input

- `url` (string, required): The product page link (https://www.basspro.com/p/...) or its keyword, e.g. yeti-rambler-30-oz-tumbler.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string, optional)
- `sku` (string | null, optional)
- `deal` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than the price, in the page's words: the CLUB card member price, a multi-buy offer, the CLUB points given on approval of the card, or a rebate.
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

### What does "Get Bass Pro Shops product" do?

Read one basspro.com product page from its URL or its URL keyword (as search-products returns it): name, brand, SKU, price and currency (US dollars), the price before a discount when the page shows one, the offers to pay less (the CLUB card member price, a multi-buy offer, the CLUB points given on approval of the card, a rebate with its form), pictures, rating and review count, the online stock status, the delivery line ("Order by 4pm E.T. for Dec 23 delivery"), the store availability line of the default store, breadcrumb, description, and the variants with their own SKU, name, price and stock. The variant read is the one the page selects first. Bass Pro Shops delivers in the US only, with one delivery promise for the whole country: ships_to is null, as the page names no delivery place. A link that no longer leads to a product page fails with an error that says where it led.

### How do I automatically get Bass Pro Shops product on basspro.com?

Ask an AI agent connected to Reduck to run reduck/basspro.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/basspro.com/get-product

### Is there a basspro.com API to get Bass Pro Shops product?

You do not need one. "Get Bass Pro Shops product" drives the real basspro.com pages in a browser, so it works whether or not basspro.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, deal, name, brand, price, coupon, images, rating, web_id, savings, currency, delivery, ships_to, variants, condition, promotion, breadcrumb, list_price, price_text, description, offer_badge, availability, review_count, stock_status, offer_form_url, shipping_price, store_availability.

### Do I need to be logged in to basspro.com?

No. It only uses pages of basspro.com that are reachable without signing in.

### Does it change anything on basspro.com, or only read data?

It only reads. It looks things up on basspro.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/basspro.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/basspro.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/basspro.com/get-product
