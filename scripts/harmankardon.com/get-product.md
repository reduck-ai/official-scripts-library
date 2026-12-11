# Get Harman Kardon US product

Automatically get Harman Kardon US product on harmankardon.com. Read one product of Harman Kardon's US store (www.harmankardon.com) from its URL or its id (the product id such as ONYX-STUDIO-8-, or a variant SKU such as HKOS8CPNAM, as search-products returns them). Returns every field of its page: name, product and variant ids, description, brand, price and price before the discount in USD, deal label (e.g. "Save 80%"), availability and in_stock, rating, review count and the reviews the page shows, pictures, breadcrumb, the color picker with each value's variant SKU and state, the spec rows, and the return window. An id or URL that is not a product of the store fails with a user error. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

- Site: harmankardon.com
- Address: `reduck/harmankardon.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/harmankardon.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/get-product
```

## Input

- `id` (string, optional): Product id (e.g. ONYX-STUDIO-8-) or variant SKU (e.g. HKOS8CPNAM).
- `url` (string, optional): Product page on www.harmankardon.com, e.g. https://www.harmankardon.com/ONYX-STUDIO-8-.html.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): In USD.
- `specs` (object, required)
- `images` (array, required)
- `rating` (number | null, required): Stars out of 5.
- `options` (array, required): The variation pickers (color).
- `reviews` (array, required): The reviews the page embeds.
- `currency` (string | null, required)
- `in_stock` (boolean | null, required)
- `image_url` (string | null, required)
- `requested` (string, required)
- `breadcrumb` (array, required)
- `list_price` (number | null, required): In USD; null when not reduced.
- `product_id` (string | null, required): Master id; null for a set.
- `variant_id` (string | null, required): SKU of the variant the page shows.
- `availability` (string | null, required): As the page writes it.
- `review_count` (integer | null, required)
- `brand` (string | null, optional)
- `deal_label` (string | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `return_days` (integer | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Harman Kardon US product" do?

Read one product of Harman Kardon's US store (www.harmankardon.com) from its URL or its id (the product id such as ONYX-STUDIO-8-, or a variant SKU such as HKOS8CPNAM, as search-products returns them). Returns every field of its page: name, product and variant ids, description, brand, price and price before the discount in USD, deal label (e.g. "Save 80%"), availability and in_stock, rating, review count and the reviews the page shows, pictures, breadcrumb, the color picker with each value's variant SKU and state, the spec rows, and the return window. An id or URL that is not a product of the store fails with a user error. Run it on a managed browser with a US proxy (browser: "cloud", country: "US"), like the other Harman stores.

### How do I automatically get Harman Kardon US product on harmankardon.com?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/get-product

### Is there a harmankardon.com API to get Harman Kardon US product?

You do not need one. "Get Harman Kardon US product" drives the real harmankardon.com pages in a browser, so it works whether or not harmankardon.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns url, name, brand, price, specs, images, rating, options, reviews, currency, in_stock, image_url, requested, breadcrumb, deal_label, list_price, price_text, product_id, variant_id, description, return_days, availability, review_count, list_price_text.

### Do I need to be logged in to harmankardon.com?

No. It only uses pages of harmankardon.com that are reachable without signing in.

### Does it change anything on harmankardon.com, or only read data?

It only reads. It looks things up on harmankardon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/harmankardon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harmankardon.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/harmankardon.com/get-product
