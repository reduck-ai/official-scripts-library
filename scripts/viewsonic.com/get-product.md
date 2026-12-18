# Get ViewSonic US product

Automatically get ViewSonic US product on viewsonic.com. Read one product of the ViewSonic US store (viewsonic.com/us) from its URL or its product id (the product_id that search-products returns). Returns name, SKU, price and price before discount when shown (null with availability Contact Sales when the store hides the price), availability, rating, review count, rating breakdown and the reviews the page shows, breadcrumb, feature bullets, every gallery picture at full size and the gallery videos, the specifications grouped as the page groups them, and the sibling models the page offers (size, resolution) with their SKU and URL. A URL or id with no product fails with a user error.

- Site: viewsonic.com
- Address: `reduck/viewsonic.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/viewsonic.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/get-product
```

## Input

- `url` (string, optional): The product page on viewsonic.com/us, as search-products returns it in url. Pass url or product_id.
- `product_id` (string, optional): The store's product id, as search-products returns it in product_id. Pass url or product_id.

## Output

- `url` (string, required): The canonical page of the product.
- `name` (string, required)
- `product_id` (string, required): The store's product id, as search-products returns it.
- `sku` (string | null, optional): The model number, for example VX3218-PC-MHD.
- `price` (number | null, optional): The price to pay, in currency. Null when the store hides the price (Contact Sales).
- `images` (array, optional): Every picture of the gallery at full size, main picture first.
- `rating` (number | null, optional): Average stars out of 5. Null when the product has no review.
- `videos` (array, optional): The links of the gallery videos (YouTube).
- `reviews` (array | null, optional): The reviews the page shows (its first page of reviews). Empty when the product has none; null when the reviews widget did not render.
- `currency` (string | null, optional): ISO 4217 code of price and list_price. Null when no price shows.
- `variants` (array, optional): The models of the same series that the page offers in its picker (size, resolution). Empty when the page has no picker.
- `image_url` (string | null, optional): Main product picture at full size.
- `breadcrumb` (array, optional)
- `buy_button` (string | null, optional): The text of the page's buy button, for example Add to Cart or Contact Sales.
- `list_price` (number | null, optional): The struck-through regular price, when the page shows one.
- `price_text` (string | null, optional)
- `description` (string | null, optional): The overview text next to the price.
- `availability` (string | null, optional): The stock the page states (for example In stock, Out of stock), else its buy button (Contact Sales).
- `review_count` (integer | null, optional)
- `specifications` (array, optional): The rows of the Specifications tab, in the page order. A name can repeat with different values.
- `feature_bullets` (array, optional): The overview bullets next to the price.
- `rating_breakdown` (object | null, optional): Number of reviews per star, for example {"5_star": 2}. Null when the reviews widget did not render.

## FAQ

### What does "Get ViewSonic US product" do?

Read one product of the ViewSonic US store (viewsonic.com/us) from its URL or its product id (the product_id that search-products returns). Returns name, SKU, price and price before discount when shown (null with availability Contact Sales when the store hides the price), availability, rating, review count, rating breakdown and the reviews the page shows, breadcrumb, feature bullets, every gallery picture at full size and the gallery videos, the specifications grouped as the page groups them, and the sibling models the page offers (size, resolution) with their SKU and URL. A URL or id with no product fails with a user error.

### How do I automatically get ViewSonic US product on viewsonic.com?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/get-product

### Is there a viewsonic.com API to get ViewSonic US product?

You do not need one. "Get ViewSonic US product" drives the real viewsonic.com pages in a browser, so it works whether or not viewsonic.com offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns sku, url, name, price, images, rating, videos, reviews, currency, variants, image_url, breadcrumb, buy_button, list_price, price_text, product_id, description, availability, review_count, specifications, feature_bullets, rating_breakdown.

### Do I need to be logged in to viewsonic.com?

No. It only uses pages of viewsonic.com that are reachable without signing in.

### Does it change anything on viewsonic.com, or only read data?

It only reads. It looks things up on viewsonic.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/viewsonic.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/viewsonic.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/viewsonic.com/get-product
