# Get HSN product

Automatically get HSN product on hsn.com. Get one HSN product from its id or its URL: title, brand, item number, price and the price before the discount in USD, the discount, the deal label and the time left on the sale price, availability, shipping, the FlexPay installment offer, whether it is on air today, breadcrumb, pictures, description and its feature list, the options (color, size) with their values and the variants, the rating, review count and rating breakdown, and the reviews the page shows first (up to 12). A product id that HSN does not have fails with an error that says so.

- Site: hsn.com
- Address: `reduck/hsn.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/hsn.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/hsn.com/get-product
```

## Input

- `product` (string, required): The HSN product id (the number at the end of its URL, as hsn.com/search-products and hsn.com/list_deals return it), or the product's URL https://www.hsn.com/products/<name>/<id>.

## Output

- `url` (string, required): The product's page.
- `title` (string | null, required)
- `product_id` (string, required): HSN's id of the product the page shows.
- `requested_id` (string, required): The product id the caller passed, or read from the URL passed.
- `deal` (object | null, optional): The sale price the product has for a limited time. Null when the site gives no end to its price.
- `badge` (string | null, optional): The label the page puts above the price, for example Hot Deal, Customer Pick or Today's Special. Null when there is none.
- `brand` (string | null, optional)
- `price` (object | null, optional): The price to pay now. Null when the page shows none.
- `images` (array, optional): Every picture of the gallery, large size, main first.
- `rating` (number | null, optional): Average stars out of 5. Null when the product has no review.
- `flexpay` (object | null, optional): HSN's installment offer. Null when the product has none.
- `options` (array, optional): The options to choose (Color, Size...), each with its values. Empty when the product has none.
- `reviews` (array, optional): The reviews the product page shows (its first page, up to 12, in the page's order). review_count gives how many there are in all.
- `in_stock` (boolean | null, optional)
- `shipping` (object, optional)
- `variants` (array, optional): The variants of the product, each with the option codes it takes.
- `image_url` (string | null, optional): Main product picture, large size.
- `breadcrumb` (array, optional)
- `list_price` (object | null, optional): The struck price the page shows next to the price, with its label in raw (for example "HSN Deal: $237.99"). Null when there is none.
- `description` (string | null, optional)
- `item_number` (string | null, optional): The item number the page shows under the title, for example 945-523.
- `availability` (string | null, optional): The page's availability, for example InStock or OutOfStock.
- `on_air_today` (boolean | null, optional): Whether HSN's TV channel shows the product today.
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional): The discount as the page writes it, for example "28% off".
- `feature_bullets` (array, optional): The list in the description (contents, sizes, materials).
- `rating_breakdown` (object | null, optional): Number of reviews per star, for example {"5_star": 37}. Null when the page shows none.

## FAQ

### What does "Get HSN product" do?

Get one HSN product from its id or its URL: title, brand, item number, price and the price before the discount in USD, the discount, the deal label and the time left on the sale price, availability, shipping, the FlexPay installment offer, whether it is on air today, breadcrumb, pictures, description and its feature list, the options (color, size) with their values and the variants, the rating, review count and rating breakdown, and the reviews the page shows first (up to 12). A product id that HSN does not have fails with an error that says so.

### How do I automatically get HSN product on hsn.com?

Ask an AI agent connected to Reduck to run reduck/hsn.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/get-product

### Is there a hsn.com API to get HSN product?

You do not need one. "Get HSN product" drives the real hsn.com pages in a browser, so it works whether or not hsn.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, deal, badge, brand, price, title, images, rating, flexpay, options, reviews, in_stock, shipping, variants, image_url, breadcrumb, list_price, product_id, description, item_number, availability, on_air_today, requested_id, review_count, discount_label, feature_bullets, rating_breakdown.

### Do I need to be logged in to hsn.com?

No. It only uses pages of hsn.com that are reachable without signing in.

### Does it change anything on hsn.com, or only read data?

It only reads. It looks things up on hsn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/hsn.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/hsn.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/hsn.com/get-product
