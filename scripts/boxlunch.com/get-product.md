# Get BoxLunch product

Automatically get BoxLunch product on boxlunch.com. Get one BoxLunch (boxlunch.com, US) product from its id or its product page link: link, name, license (the franchise the page names), price shown and price before the discount in US dollars, whether the price is a starting price, promotion labels, stock line, delivery line, rating out of 5, review count and first reviews, pictures, description, category path, restrictions (for example "Final Sale, No Returns"), the sizes and colors with their availability, and the id of each size. The id or link of one size gives that size, with its own price and stock line. While a product with sizes has none picked, the page shows no stock line and availability is null: see options and variants. An id or link that BoxLunch does not know fails with a message that says so.

- Site: boxlunch.com
- Address: `reduck/boxlunch.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boxlunch.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boxlunch.com/get-product
```

## Input

- `product` (string, required): Product id (the number at the end of a product link, for example 36410146) or product link. The id or link of one size gives that size.

## Output

- `id` (string, required): Product id, for Get BoxLunch product.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price shown, in US dollars. When price_is_from is true, the lowest price of the sizes. A "buy one, get one" offer or a code (see coupon) is not in it.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: a code to enter at checkout with the saving it gives ("50% Off + Extra 50% Off, Code: EXTRA50": the extra 50% is not in price), or a "buy one, get one" offer ("BOGO 30% Off"). Null when the page shows none.
- `images` (array, required): The pictures of the gallery, main one first.
- `rating` (number | null, required): Average customer rating out of 5. Null when no one rated the product.
- `license` (string | null, required): The franchise the page names, for example "Cars | Disney Pixar".
- `options` (array, required): The choices of the page (size, color), with the one picked.
- `reviews` (array, required): The first reviews of the page (8 at most), most recent first. Ratings with no text count in review_count and are not listed.
- `currency` (string | null, required): The currency of price, as a code: USD. Null when price is null.
- `delivery` (string | null, required): The first delivery method the page lists, in its words, with its condition.
- `ships_to` (string | null, required): Null: BoxLunch names no delivery place. Its delivery is one promise for the United States.
- `variants` (array, required): Every size of the product. The page of one size lists that size only.
- `condition` (string | null, required): Null: BoxLunch shows no condition.
- `master_id` (string, required): Id of the product that holds every size. The same as id for a product with no size picked.
- `list_price` (number | null, required): The price before the discount, in US dollars. Null when the page shows none.
- `promotions` (array, required): The labels shown under the price, for example "BOGO 50% Off", "70% Off Holiday Deals" or "Available For Delivery After 12/25".
- `breadcrumbs` (array, required)
- `description` (string | null, required)
- `availability` (string | null, required): The stock line of Ship to Me ("In Stock"). When the item cannot be shipped, the store pickup line, or "Unavailable for Shipping" when it cannot be picked up either. Null while a product with sizes has none picked: options and variants tell which sizes are available.
- `restrictions` (array, required): Restrictions the page states, for example "Final Sale, No Returns".
- `review_count` (integer | null, required): Number of reviews shown beside the stars. Null when no one rated the product.
- `price_is_from` (boolean, required): True when the page writes "From" before the price.
- `shipping_price` (number | null, required): Null: the page gives free delivery only over an order total, and no other delivery price.

## FAQ

### What does "Get BoxLunch product" do?

Get one BoxLunch (boxlunch.com, US) product from its id or its product page link: link, name, license (the franchise the page names), price shown and price before the discount in US dollars, whether the price is a starting price, promotion labels, stock line, delivery line, rating out of 5, review count and first reviews, pictures, description, category path, restrictions (for example "Final Sale, No Returns"), the sizes and colors with their availability, and the id of each size. The id or link of one size gives that size, with its own price and stock line. While a product with sizes has none picked, the page shows no stock line and availability is null: see options and variants. An id or link that BoxLunch does not know fails with a message that says so.

### How do I automatically get BoxLunch product on boxlunch.com?

Ask an AI agent connected to Reduck to run reduck/boxlunch.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boxlunch.com/get-product

### Is there a boxlunch.com API to get BoxLunch product?

You do not need one. "Get BoxLunch product" drives the real boxlunch.com pages in a browser, so it works whether or not boxlunch.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, price, coupon, images, rating, license, options, reviews, currency, delivery, ships_to, variants, condition, master_id, list_price, promotions, breadcrumbs, description, availability, restrictions, review_count, price_is_from, shipping_price.

### Do I need to be logged in to boxlunch.com?

No. It only uses pages of boxlunch.com that are reachable without signing in.

### Does it change anything on boxlunch.com, or only read data?

It only reads. It looks things up on boxlunch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boxlunch.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boxlunch.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boxlunch.com/get-product
