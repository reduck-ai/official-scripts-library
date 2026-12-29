# Get Animalis product

Automatically get Animalis product on animalis.com. Read one product of the Animalis pet store (animalis.com, France) from its URL or its id (a product id such as PM97227_M, or a size's id such as 5254): name, brand, price of the selected size, price before a discount and the discount badge, coupon, promotions, unit price, pictures, rating and review count, each size with its price and stock, and the store pickup and home delivery options as the page writes them. coupon is what the shopper must do to pay less than price, in the store's words: a multi-buy offer with its condition, and the code of the store's banner, for example for a first order; it is never taken off price. A size's URL or id reads that size. Throws when the product does not exist.

- Site: animalis.com
- Address: `reduck/animalis.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/animalis.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/animalis.com/get-product
```

## Input

- `id` (string, optional): The product's id (PM97227_M) or a size's id (5254), when there is no URL.
- `url` (string, optional): The URL of the product's page on animalis.com, as search-products returns it, or of one of its sizes.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the site's words: the product's multi-buy offer with its condition, the code of the store's banner. Not taken off price. Null when there is none.
- `rating` (number | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `variants` (array, optional)
- `condition` (string | null, optional)
- `fulfilment` (array, optional)
- `list_price` (number | null, optional)
- `promotions` (array, optional)
- `unit_price` (string | null, optional)
- `variant_id` (string | null, optional)
- `breadcrumbs` (array, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get Animalis product" do?

Read one product of the Animalis pet store (animalis.com, France) from its URL or its id (a product id such as PM97227_M, or a size's id such as 5254): name, brand, price of the selected size, price before a discount and the discount badge, coupon, promotions, unit price, pictures, rating and review count, each size with its price and stock, and the store pickup and home delivery options as the page writes them. coupon is what the shopper must do to pay less than price, in the store's words: a multi-buy offer with its condition, and the code of the store's banner, for example for a first order; it is never taken off price. A size's URL or id reads that size. Throws when the product does not exist.

### How do I automatically get Animalis product on animalis.com?

Ask an AI agent connected to Reduck to run reduck/animalis.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/animalis.com/get-product

### Is there a animalis.com API to get Animalis product?

You do not need one. "Get Animalis product" drives the real animalis.com pages in a browser, so it works whether or not animalis.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, gtin, name, brand, price, coupon, images, rating, currency, delivery, ships_to, variants, condition, fulfilment, list_price, promotions, unit_price, variant_id, breadcrumbs, availability, review_count, discount_label, shipping_price.

### Do I need to be logged in to animalis.com?

No. It only uses pages of animalis.com that are reachable without signing in.

### Does it change anything on animalis.com, or only read data?

It only reads. It looks things up on animalis.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/animalis.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/animalis.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/animalis.com/get-product
