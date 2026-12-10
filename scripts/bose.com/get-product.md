# Get Bose US product

Automatically get Bose US product on bose.com. Read one product of Bose's US store (bose.com) from its URL or its product id (e.g. QCUH2-HEADPHONEARN, or a SET-... bundle). Returns name, product and variant ids, URL, the price and price before the discount in USD, the deal label, stock, rating and review count, breadcrumb, pictures, color options, description, the specification table, and the reviews the page shows (Bazaarvoice; the rest have pages of their own).

- Site: bose.com
- Address: `reduck/bose.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.com/get-product
```

## Input

- `url` (string, optional): Product page on www.bose.com, e.g. a url from search-products or list_deals (it can carry a color).
- `product_id` (string, optional): Bose product id, e.g. QCUH2-HEADPHONEARN or SET-QCH-CUSHIONKIT. Give url or product_id.

## Output

- `url` (string, required): The product page read.
- `name` (string | null, required)
- `price` (number | null, required): Current price shown, in USD.
- `images` (array, required): Pictures of the gallery, in page order.
- `rating` (number | null, required): Average stars out of 5.
- `options` (array, required): The variant pickers (Color). Empty when the product has none.
- `reviews` (array, required): The reviews the page shows (a few; the others are on their own pages).
- `currency` (string | null, required): USD.
- `in_stock` (boolean, required): True when the page offers Add to Cart for the variant shown.
- `requested` (string, required): The url or product_id passed in.
- `attributes` (object, required): Rows of the specification table, name to value.
- `list_price` (number | null, required): Crossed-out price shown, in USD. Null when not reduced.
- `product_id` (string | null, required): Bose product id of the page.
- `variant_id` (string | null, required): Id of the variant the page shows.
- `review_count` (integer | null, required)
- `breadcrumb` (array, optional): Category path of the page.
- `deal_label` (string | null, optional): The deal message next to the price, e.g. "Save $100". Null when none.
- `price_text` (string | null, optional): Current price as the page writes it.
- `description` (string | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Bose US product" do?

Read one product of Bose's US store (bose.com) from its URL or its product id (e.g. QCUH2-HEADPHONEARN, or a SET-... bundle). Returns name, product and variant ids, URL, the price and price before the discount in USD, the deal label, stock, rating and review count, breadcrumb, pictures, color options, description, the specification table, and the reviews the page shows (Bazaarvoice; the rest have pages of their own).

### How do I automatically get Bose US product on bose.com?

Ask an AI agent connected to Reduck to run reduck/bose.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/get-product

### Is there a bose.com API to get Bose US product?

You do not need one. "Get Bose US product" drives the real bose.com pages in a browser, so it works whether or not bose.com offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns url, name, price, images, rating, options, reviews, currency, in_stock, requested, attributes, breadcrumb, deal_label, list_price, price_text, product_id, variant_id, description, review_count, list_price_text.

### Do I need to be logged in to bose.com?

No. It only uses pages of bose.com that are reachable without signing in.

### Does it change anything on bose.com, or only read data?

It only reads. It looks things up on bose.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.com/get-product
