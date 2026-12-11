# Get JBL US product

Automatically get JBL US product on jbl.com. Read one product of JBL's US store (www.jbl.com) from its URL or its id (the product id such as TUNE530BT, or a variant SKU such as JBLT530BTWHTAM, as search-products returns them). Returns every field of its page: name, product and variant ids, description, brand, price and price before the discount in USD, deal label (e.g. "Save 50%"), availability and in_stock, rating, review count and the reviews the page shows, pictures, breadcrumb, the color picker with each value's variant SKU and state, the spec rows, and the return window. A set (two products sold together) has no product id and one color picker per product of the set. An id or URL that is not a product of the store fails with a user error. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

- Site: jbl.com
- Address: `reduck/jbl.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/jbl.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/jbl.com/get-product
```

## Input

- `id` (string, optional): Product id (e.g. TUNE530BT) or variant SKU (e.g. JBLT530BTWHTAM), as search-products returns them in product_id and variant_id.
- `url` (string, optional): Product page on www.jbl.com, e.g. https://www.jbl.com/TUNE530BT.html (the url of a search-products item).

## Output

- `url` (string, required): The product page read.
- `name` (string | null, required)
- `price` (number | null, required): Current price shown, in USD.
- `specs` (object, required): The spec rows of the page, label to value, e.g. {"Driver size (mm)": "33"}.
- `images` (array, required): Every picture of the gallery, main one first.
- `rating` (number | null, required): Average stars out of 5. Null when the product has no reviews.
- `options` (array, required): The variation pickers of the page (color), in page order; a set has one per product of the set. Empty when the page has none.
- `reviews` (array, required): The reviews the page embeds (usually the latest one); all of them are in the reviews panel.
- `currency` (string | null, required): USD; null when no price shows.
- `in_stock` (boolean | null, required): Whether the store marks the variant available to order. Null when the page does not say (sets).
- `image_url` (string | null, required): Main picture.
- `requested` (string, required): The url or id passed in.
- `breadcrumb` (array, required): Category path, e.g. ["Headphones", "On-Ear Headphones"].
- `list_price` (number | null, required): Crossed-out price shown, in USD. Null when not reduced.
- `product_id` (string | null, required): JBL product id (master), e.g. TUNE530BT. Null for a set.
- `variant_id` (string | null, required): SKU of the variant the page shows, e.g. JBLT530BTBLKAM (the set id for a set).
- `availability` (string | null, required): The availability message as the page writes it, e.g. "In stock" or "This item is currently not available.".
- `review_count` (integer | null, required)
- `brand` (string | null, optional)
- `deal_label` (string | null, optional): The page's discount badge, e.g. "Save 50%".
- `price_text` (string | null, optional): Current price as the page writes it.
- `description` (string | null, optional)
- `return_days` (integer | null, optional): Days to return the product, from the store's return policy. Null when the page states none.
- `list_price_text` (string | null, optional): Crossed-out price as the page writes it.

## FAQ

### What does "Get JBL US product" do?

Read one product of JBL's US store (www.jbl.com) from its URL or its id (the product id such as TUNE530BT, or a variant SKU such as JBLT530BTWHTAM, as search-products returns them). Returns every field of its page: name, product and variant ids, description, brand, price and price before the discount in USD, deal label (e.g. "Save 50%"), availability and in_stock, rating, review count and the reviews the page shows, pictures, breadcrumb, the color picker with each value's variant SKU and state, the spec rows, and the return window. A set (two products sold together) has no product id and one color picker per product of the set. An id or URL that is not a product of the store fails with a user error. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"): other browsers are sent to another country's JBL store.

### How do I automatically get JBL US product on jbl.com?

Ask an AI agent connected to Reduck to run reduck/jbl.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/get-product

### Is there a jbl.com API to get JBL US product?

You do not need one. "Get JBL US product" drives the real jbl.com pages in a browser, so it works whether or not jbl.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns url, name, brand, price, specs, images, rating, options, reviews, currency, in_stock, image_url, requested, breadcrumb, deal_label, list_price, price_text, product_id, variant_id, description, return_days, availability, review_count, list_price_text.

### Do I need to be logged in to jbl.com?

No. It only uses pages of jbl.com that are reachable without signing in.

### Does it change anything on jbl.com, or only read data?

It only reads. It looks things up on jbl.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/jbl.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/jbl.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/jbl.com/get-product
