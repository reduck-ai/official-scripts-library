# Get Comfrt product

Automatically get Comfrt product on comfrt.com. Read one product of Comfrt (comfrt.com), the shop for hoodies, blankets and loungewear, from its URL (Search Comfrt products and List Comfrt deals give it) or its handle. Returns the variant the page selects, or the one the URL or variant_id names: price, the struck-through "Comp. Value" price, the extra discount the page states (coupon), stock line, pictures, rating and review count; and the product's options, every variant with its price and stock, description, fabric and care, shipping and return policy, bundle offer and first six reviews. country shows the price for another country, as the shop's Region picker does: the prices of the other variants are then null, and so is the price of a sold-out variant that the shop does not price there. A product the shop does not have fails with an error that says so.

- Site: comfrt.com
- Address: `reduck/comfrt.com/get-product`
- Updated: 2026-12-30 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/comfrt.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/comfrt.com/get-product
```

## Input

- `url` (string, required): The URL of the product page, with the variant in ?variant= when it has one (for example https://comfrt.com/products/minimalist-hoodie?variant=43780433608748), or the product's handle (minimalist-hoodie).
- `country` (string, optional): The country code (CA, GB, NL) of the shopper, from the shop's Region picker: the price is that country's, in its currency.
- `variant_id` (string, optional): The variant to read, as variants gives it. Omit to read the one of the URL, else the one the page selects.

## Output

- `id` (string, required): The product's handle.
- `url` (string, required): The page of the variant read.
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The extra discount or offer the page states under the price, in its words. Null when it states none.
- `images` (array, required): The gallery of the color read.
- `rating` (number | null, required): Average stars out of 5, as the page shows it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line of the page's top bar.
- `ships_to` (string | null, required): The country of the page's Region picker.
- `condition` (string | null, required): Null: the shop states none.
- `list_price` (number | null, required): The struck-through price. Null when the page strikes none.
- `availability` (string | null, required): The stock line of the variant read, for example "In-Stock: Ready to Ship", "Worth the Wait: Estimated to Ship Mar 30" (a pre-order) or "Sold Out".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives delivery only under a condition.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `bundle` (object | null, optional): The bundle the page offers with this product.
- `notice` (string | null, optional): The notice of the page about this product, for example a final sale.
- `details` (array, optional): The sections of the page, such as Size & Fit, Fabric & Care and Shipping & Return Policy.
- `options` (array, optional)
- `reviews` (array | null, optional): The first reviews of the page. Null when they did not load.
- `features` (array, optional)
- `variants` (array, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `variant_id` (string | null, optional): The variant read.
- `description` (string | null, optional)
- `member_offer` (string | null, optional): What the shop's club gives on this product.
- `product_type` (string | null, optional)
- `announcements` (array, optional): The lines of the bar at the top of the page.
- `list_price_label` (string | null, optional): What the shop calls the struck-through price.
- `selected_options` (object, optional): The options of the variant read, for example {"Color": "Berry", "Size": "M"}.

## FAQ

### What does "Get Comfrt product" do?

Read one product of Comfrt (comfrt.com), the shop for hoodies, blankets and loungewear, from its URL (Search Comfrt products and List Comfrt deals give it) or its handle. Returns the variant the page selects, or the one the URL or variant_id names: price, the struck-through "Comp. Value" price, the extra discount the page states (coupon), stock line, pictures, rating and review count; and the product's options, every variant with its price and stock, description, fabric and care, shipping and return policy, bundle offer and first six reviews. country shows the price for another country, as the shop's Region picker does: the prices of the other variants are then null, and so is the price of a sold-out variant that the shop does not price there. A product the shop does not have fails with an error that says so.

### How do I automatically get Comfrt product on comfrt.com?

Ask an AI agent connected to Reduck to run reduck/comfrt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comfrt.com/get-product

### Is there a comfrt.com API to get Comfrt product?

You do not need one. "Get Comfrt product" drives the real comfrt.com pages in a browser, so it works whether or not comfrt.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country, variant_id.

### What does it return?

It returns id, sku, url, name, brand, price, bundle, coupon, images, notice, rating, details, options, reviews, currency, delivery, features, ships_to, variants, condition, breadcrumb, list_price, price_text, product_id, variant_id, description, availability, member_offer, product_type, review_count, announcements, shipping_price, list_price_label, selected_options.

### Do I need to be logged in to comfrt.com?

No. It only uses pages of comfrt.com that are reachable without signing in.

### Does it change anything on comfrt.com, or only read data?

It only reads. It looks things up on comfrt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/comfrt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comfrt.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/comfrt.com/get-product
