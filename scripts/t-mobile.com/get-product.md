# Get a T-Mobile product

Automatically get a T-Mobile product on t-mobile.com. Read one product of T-Mobile's online store from its page URL (a phone, watch, tablet, hotspot or accessory, as search-products and list_deals return it). Returns the variant the URL selects (by its sku parameter, else the page's default) with its SKU and GTIN, name, brand, colour and size, price today and full price before the promotion in USD, the monthly installment and its number of months, stock, pictures and description, plus every variant (colour, storage) of the product with the same price fields, and the rating when the page has one.

- Site: t-mobile.com
- Address: `reduck/t-mobile.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/t-mobile.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/get-product
```

## Input

- `url` (string, required): The product page on www.t-mobile.com (for example /cell-phone/samsung-galaxy-s26?sku=610214689450 or /accessory/...), as search-products and list_deals return it. Its sku parameter selects the variant.

## Output

- `url` (string, required): The product page read.
- `name` (string, required): Name of the variant (with colour and storage for a device).
- `images` (array, required): Pictures of the variant.
- `sku_id` (string, required): SKU of the variant returned.
- `currency` (string, required): Currency of every price: USD.
- `variants` (array, required): Every variant of the product (one for a product without variants).
- `gtin` (string | null, optional): GTIN (UPC) of the variant.
- `size` (string | null, optional): Storage or size of the variant.
- `brand` (string | null, optional): Brand.
- `color` (string | null, optional): Colour of the variant.
- `price` (number | null, optional): Price today after the site's promotion, as the page lists it (0 when a device is On Us with bill credits).
- `months` (integer | null, optional): Number of monthly installments.
- `rating` (number | null, optional): Average rating out of 5, when the page has one.
- `list_price` (number | null, optional): Full price the page strikes through, before the promotion.
- `description` (string | null, optional): Description of the product, as the page's summary gives it.
- `availability` (string | null, optional): Stock as the page states it (InStock, OutOfStock, PreOrder...).
- `product_name` (string | null, optional): Name of the product without the variant.
- `review_count` (integer | null, optional): Number of reviews, when the page has a rating.
- `monthly_price` (number | null, optional): Monthly installment after the promotion.
- `product_group_id` (string | null, optional): T-Mobile's id of the product with all its variants, when the page has variants.

## FAQ

### What does "Get a T-Mobile product" do?

Read one product of T-Mobile's online store from its page URL (a phone, watch, tablet, hotspot or accessory, as search-products and list_deals return it). Returns the variant the URL selects (by its sku parameter, else the page's default) with its SKU and GTIN, name, brand, colour and size, price today and full price before the promotion in USD, the monthly installment and its number of months, stock, pictures and description, plus every variant (colour, storage) of the product with the same price fields, and the rating when the page has one.

### How do I automatically get a T-Mobile product on t-mobile.com?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/get-product

### Is there a t-mobile.com API to get a T-Mobile product?

You do not need one. "Get a T-Mobile product" drives the real t-mobile.com pages in a browser, so it works whether or not t-mobile.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, gtin, name, size, brand, color, price, images, months, rating, sku_id, currency, variants, list_price, description, availability, product_name, review_count, monthly_price, product_group_id.

### Do I need to be logged in to t-mobile.com?

No. It only uses pages of t-mobile.com that are reachable without signing in.

### Does it change anything on t-mobile.com, or only read data?

It only reads. It looks things up on t-mobile.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/t-mobile.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/t-mobile.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/t-mobile.com/get-product
