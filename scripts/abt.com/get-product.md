# Get Abt product

Automatically get Abt product on abt.com. Read one Abt (abt.com) product page by its product id or URL. Returns the product id, URL, title, brand, manufacturer model, Abt model, UPC/EAN, color, description, price in US dollars and the price before a deal with its label (for example "Comp. Value"), the savings line as Abt writes it (for example a rebate and when it ends), the offer badges (for example "Rebates Available"), availability and condition, rating and review count with the link to all reviews, every picture, breadcrumb, key features, the spec table, dimensions, the other variants (colors) with their ids and links, the shipping line, the return window and the seller. Reviews themselves are read with Get Abt product reviews. An unknown product id is refused.

- Site: abt.com
- Address: `reduck/abt.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/abt.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/abt.com/get-product
```

## Input

- `url` (string, optional): An abt.com product page URL, ending in /p/<id>.html. Used when product_id is not given.
- `product_id` (string, optional): Abt product id, as in /p/<id>.html (product_id of search-products or list_deals).

## Output

- `url` (string, required): The page's canonical URL.
- `price` (number | null, required): The price the page shows, in US dollars.
- `title` (string | null, required)
- `badges` (array, required): Offer buttons of the price box, for example Rebates Available.
- `images` (array, required): Every picture of the page, main one first.
- `options` (array, required): The option groups of the price box (for example Screen Size, or Related Products), each value with its price, product and link; selected marks the product of this page.
- `currency` (string | null, required)
- `variants` (array, required): The other color versions the page declares in its product data.
- `attributes` (object, required): The spec table, name to value; units are kept in the value.
- `breadcrumb` (array, required)
- `product_id` (string, required)
- `key_features` (array, required)
- `requested_product_id` (string, required): The product id asked for.
- `gtin` (string | null, optional): UPC/EAN as the page declares it.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `model` (string | null, optional): The manufacturer's model number.
- `rating` (number | null, optional): Average stars out of 5.
- `seller` (string | null, optional)
- `shipping` (string | null, optional): The shipping line, for example Free Shipping.
- `abt_model` (string | null, optional): Abt's own model number (sku).
- `condition` (string | null, optional): NewCondition, RefurbishedCondition…
- `image_url` (string | null, optional)
- `dimensions` (object, optional): height, width, depth and weight with their unit, when declared.
- `list_price` (number | null, optional): The price before a deal, when the page shows one.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `return_days` (integer | null, optional): The return window the page declares, in days.
- `reviews_url` (string | null, optional): The page with all reviews.
- `availability` (string | null, optional): The availability the page declares: InStock, OutOfStock, PreOrder, BackOrder…
- `returns_text` (string | null, optional): The returns line of the page, for example an extended holiday return date.
- `review_count` (integer | null, optional)
- `savings_text` (string | null, optional): The savings line under the price as Abt writes it, for example a rebate and its end date.
- `list_price_text` (string | null, optional)
- `list_price_label` (string | null, optional): The site's label for that price, for example Comp. Value.

## FAQ

### What does "Get Abt product" do?

Read one Abt (abt.com) product page by its product id or URL. Returns the product id, URL, title, brand, manufacturer model, Abt model, UPC/EAN, color, description, price in US dollars and the price before a deal with its label (for example "Comp. Value"), the savings line as Abt writes it (for example a rebate and when it ends), the offer badges (for example "Rebates Available"), availability and condition, rating and review count with the link to all reviews, every picture, breadcrumb, key features, the spec table, dimensions, the other variants (colors) with their ids and links, the shipping line, the return window and the seller. Reviews themselves are read with Get Abt product reviews. An unknown product id is refused.

### How do I automatically get Abt product on abt.com?

Ask an AI agent connected to Reduck to run reduck/abt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/get-product

### Is there a abt.com API to get Abt product?

You do not need one. "Get Abt product" drives the real abt.com pages in a browser, so it works whether or not abt.com offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns url, gtin, brand, color, model, price, title, badges, images, rating, seller, options, currency, shipping, variants, abt_model, condition, image_url, attributes, breadcrumb, dimensions, list_price, price_text, product_id, description, return_days, reviews_url, availability, key_features, returns_text, review_count, savings_text, list_price_text, list_price_label, requested_product_id.

### Do I need to be logged in to abt.com?

No. It only uses pages of abt.com that are reachable without signing in.

### Does it change anything on abt.com, or only read data?

It only reads. It looks things up on abt.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/abt.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/abt.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/abt.com/get-product
