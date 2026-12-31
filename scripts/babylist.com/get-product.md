# Get Babylist product

Automatically get Babylist product on babylist.com. Read one product of the Babylist Shop from its page URL, for the variant the URL selects: name, brand, price, struck-through list price, sale badge, a promo code offer (coupon), the gallery, stock line and whether Babylist sells it now, rating and review count, badges, FSA and HSA eligibility, the shipping line with its condition, every variant (color, size) with its URL, price and stock, the other stores the page lists with their price, highlights, description, details, breadcrumbs and GTIN. Prices are in US dollars. A URL that Babylist sends back to its shop home fails with a not found error.

- Site: babylist.com
- Address: `reduck/babylist.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/babylist.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/babylist.com/get-product
```

## Input

- `url` (string, required): The product page, https://www.babylist.com/gp/<slug>/<generic id>/<product id>, as search-products and list_deals give it.

## Output

- `id` (string, required): Babylist's id of the variant, the last number of its URL.
- `url` (string, required): The product page, as get-product takes it.
- `name` (string, required): The product's name, as the page's title gives it, with the selected variant.
- `price` (number | null, required): The price of the selected variant, in US dollars.
- `coupon` (string | null, required): A promo code offer the page shows ("$250 off with NUNATAVONEXXT26"). price does not include it.
- `images` (array, required): The gallery of the selected variant, main picture first.
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line of the page, with its condition ("Free shipping & returns for Babylist orders $45+"). Null when none.
- `ships_to` (string | null, required): Null: Babylist names no delivery place; its prices are for the United States.
- `variants` (array, required)
- `condition` (string | null, required): Null: Babylist sells new items and states no condition.
- `list_price` (number | null, required): The struck-through price beside price. Null when none.
- `availability` (string | null, required): The stock line of the selected variant ("Out of stock (Back in 1-2 weeks)"), else its ship-by line. Null when the page shows neither.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: Babylist's shipping is free only above a basket total, a condition.
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `specs` (string | null, optional): The Details list, as text.
- `badges` (array, optional): Badges of the product, such as Babylist Exclusive.
- `variant` (object, optional): The attributes of the selected variant (color, size).
- `in_stock` (boolean, optional): Whether Babylist sells the selected variant now (Add to Cart).
- `highlights` (string | null, optional): The highlights list of the Overview, as text.
- `breadcrumbs` (array, optional)
- `description` (string | null, optional): The description, as text.
- `other_offers` (array, optional): Other stores the page lists for this variant, with their price.
- `discount_label` (string | null, optional): The sale badge beside the price ("20% off").
- `fsa_hsa_eligible` (boolean, optional)
- `generic_product_id` (string | null, optional): Babylist's id of the product with all its variants.

## FAQ

### What does "Get Babylist product" do?

Read one product of the Babylist Shop from its page URL, for the variant the URL selects: name, brand, price, struck-through list price, sale badge, a promo code offer (coupon), the gallery, stock line and whether Babylist sells it now, rating and review count, badges, FSA and HSA eligibility, the shipping line with its condition, every variant (color, size) with its URL, price and stock, the other stores the page lists with their price, highlights, description, details, breadcrumbs and GTIN. Prices are in US dollars. A URL that Babylist sends back to its shop home fails with a not found error.

### How do I automatically get Babylist product on babylist.com?

Ask an AI agent connected to Reduck to run reduck/babylist.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babylist.com/get-product

### Is there a babylist.com API to get Babylist product?

You do not need one. "Get Babylist product" drives the real babylist.com pages in a browser, so it works whether or not babylist.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, gtin, name, brand, price, specs, badges, coupon, images, rating, variant, currency, delivery, in_stock, ships_to, variants, condition, highlights, list_price, breadcrumbs, description, availability, other_offers, review_count, discount_label, shipping_price, fsa_hsa_eligible, generic_product_id.

### Do I need to be logged in to babylist.com?

No. It only uses pages of babylist.com that are reachable without signing in.

### Does it change anything on babylist.com, or only read data?

It only reads. It looks things up on babylist.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/babylist.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/babylist.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/babylist.com/get-product
