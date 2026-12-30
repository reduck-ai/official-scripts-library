# Get a BigBadToyStore product

Automatically get a BigBadToyStore product on bigbadtoystore.com. Read one BigBadToyStore product from its page URL (as search-products returns it): name, maker (company) and brand, the price in US dollars of the selected package grade, the struck-through list price and the sale banner when it is on sale, its status (In stock, Pre-order with its estimated arrival, Sold out), notices of the buy box such as a down payment or a shipping restriction, the package grades (BBTS Mint, Substandard, Damaged) with the status of each and their links, series, pictures, and the flat-rate shipping line. The shop shows no ratings or reviews, so rating and review_count are null. A link to a product that no longer exists fails with a not_found error.

- Site: bigbadtoystore.com
- Address: `reduck/bigbadtoystore.com/get-product`
- Updated: 2026-12-29 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bigbadtoystore.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bigbadtoystore.com/get-product
```

## Input

- `url` (string, required): The product page URL, e.g. https://www.bigbadtoystore.com/product/tiger-bunny-figuartszero-kaburagi-t-kotetsu-exclusive-783?variation=1362. Its variation parameter picks the package grade; without it, the shop's default.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the selected package grade, in US dollars.
- `images` (array, required)
- `currency` (string | null, required)
- `sale` (string | null, optional): The sale banner, e.g. ON SALE! SAVE 85%. Null when the item is not on sale.
- `brand` (string | null, optional)
- `coupon` (null, optional): The page shows no coupon.
- `rating` (number | null, optional)
- `series` (array, optional)
- `status` (string | null, optional): IN STOCK, PRE-ORDER, SOLD OUT..., as the page writes it.
- `company` (string | null, optional): The maker, as the page writes it after BY.
- `notices` (array, optional): Other lines of the buy box, e.g. a non-refundable down payment or This item only ships to United States.
- `delivery` (string | null, optional): The shipping line of the page, e.g. This item qualifies for $6 Flat Rate Shipping in the United States. Terms apply.
- `ships_to` (string | null, optional): Null: the shop has no place picker.
- `condition` (string | null, optional): The selected package grade, e.g. BBTS Mint.
- `list_price` (number | null, optional): The struck-through price beside the sale price. Null when none is struck.
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `variations` (array, optional)
- `availability` (string | null, optional): The status and its detail together.
- `review_count` (integer | null, optional)
- `variation_id` (string | null, optional): The id of the selected package grade.
- `status_detail` (string | null, optional): The line under the status, e.g. Estimated to arrive 2nd Quarter 2028.
- `shipping_price` (number | null, optional): Null: the flat rate comes with terms.

## FAQ

### What does "Get a BigBadToyStore product" do?

Read one BigBadToyStore product from its page URL (as search-products returns it): name, maker (company) and brand, the price in US dollars of the selected package grade, the struck-through list price and the sale banner when it is on sale, its status (In stock, Pre-order with its estimated arrival, Sold out), notices of the buy box such as a down payment or a shipping restriction, the package grades (BBTS Mint, Substandard, Damaged) with the status of each and their links, series, pictures, and the flat-rate shipping line. The shop shows no ratings or reviews, so rating and review_count are null. A link to a product that no longer exists fails with a not_found error.

### How do I automatically get a BigBadToyStore product on bigbadtoystore.com?

Ask an AI agent connected to Reduck to run reduck/bigbadtoystore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigbadtoystore.com/get-product

### Is there a bigbadtoystore.com API to get a BigBadToyStore product?

You do not need one. "Get a BigBadToyStore product" drives the real bigbadtoystore.com pages in a browser, so it works whether or not bigbadtoystore.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, sale, brand, price, coupon, images, rating, series, status, company, notices, currency, delivery, ships_to, condition, list_price, price_text, product_id, variations, availability, review_count, variation_id, status_detail, shipping_price.

### Do I need to be logged in to bigbadtoystore.com?

No. It only uses pages of bigbadtoystore.com that are reachable without signing in.

### Does it change anything on bigbadtoystore.com, or only read data?

It only reads. It looks things up on bigbadtoystore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bigbadtoystore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bigbadtoystore.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bigbadtoystore.com/get-product
