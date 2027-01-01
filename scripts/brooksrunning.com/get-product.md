# Get Brooks Running product

Automatically get Brooks Running product on brooksrunning.com. Read one product of the Brooks Running store from its link or its id: name, price, price before a discount, discount label, currency, pictures, badge, stock line, promotions, rating and review count, the latest reviews, description, specifications, awards, returns promise, and its options (color, size, width…), each value with its link and whether it is sold out. The price, pictures and sizes are those of the color the page selects: pass the link of another color, from options, to read it. The store shows a stock line (for example Just 2 left in this size, or OUT OF STOCK) only once a size is selected or when all is sold out: pass the link of a size to read it. country opens the product in the store of another country, in its currency and language. A product the store does not sell is refused.

- Site: brooksrunning.com
- Address: `reduck/brooksrunning.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/brooksrunning.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/brooksrunning.com/get-product
```

## Input

- `id` (string, optional): The product id, for example 120465. Give url or id.
- `url` (string, optional): The link of the product, from Search Brooks Running products, List Brooks Running deals or the options of an earlier read. Give url or id.
- `country` (string, optional): The country to deliver to, as a code (GB). Default: the one of the link, else US.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `badge` (string | null, optional): The label on the picture, for example New Markdown.
- `price` (number | null, optional): The price of the selected color. Null when the page shows none, as for a product sold out for good.
- `awards` (array, optional)
- `coupon` (string | null, optional): The promotions of the page that are not a free gift, in its words. Null when it shows none.
- `images` (array, optional)
- `rating` (number | null, optional): Average stars out of 5.
- `options` (array, optional)
- `returns` (string | null, optional)
- `reviews` (array | null, optional): The reviews the page shows. Null when they could not be read.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery message of the page, with its condition, for example Members get free shipping.
- `ships_to` (string | null, optional): The country the store's location picker marks.
- `condition` (string | null, optional): Null: the store states no condition.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The price the page strikes through. Null when it strikes none.
- `price_text` (string | null, optional)
- `promotions` (array | null, optional): The offers of the page, with their terms. Null when they could not be read.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, for the selected color, size and width. Null when it shows none: sold_out of options then says what can be had.
- `members_only` (string | null, optional): What the page says when only members can buy the product now. Null for a product all can buy.
- `review_count` (integer | null, optional)
- `announcements` (array, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional): Null: the store gives no delivery price before the checkout, only the condition in delivery.
- `specifications` (array, optional)

## FAQ

### What does "Get Brooks Running product" do?

Read one product of the Brooks Running store from its link or its id: name, price, price before a discount, discount label, currency, pictures, badge, stock line, promotions, rating and review count, the latest reviews, description, specifications, awards, returns promise, and its options (color, size, width…), each value with its link and whether it is sold out. The price, pictures and sizes are those of the color the page selects: pass the link of another color, from options, to read it. The store shows a stock line (for example Just 2 left in this size, or OUT OF STOCK) only once a size is selected or when all is sold out: pass the link of a size to read it. country opens the product in the store of another country, in its currency and language. A product the store does not sell is refused.

### How do I automatically get Brooks Running product on brooksrunning.com?

Ask an AI agent connected to Reduck to run reduck/brooksrunning.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksrunning.com/get-product

### Is there a brooksrunning.com API to get Brooks Running product?

You do not need one. "Get Brooks Running product" drives the real brooksrunning.com pages in a browser, so it works whether or not brooksrunning.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, badge, price, awards, coupon, images, rating, options, returns, reviews, currency, delivery, ships_to, condition, breadcrumb, list_price, price_text, promotions, description, availability, members_only, review_count, announcements, discount_label, shipping_price, specifications.

### Do I need to be logged in to brooksrunning.com?

No. It only uses pages of brooksrunning.com that are reachable without signing in.

### Does it change anything on brooksrunning.com, or only read data?

It only reads. It looks things up on brooksrunning.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/brooksrunning.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/brooksrunning.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/brooksrunning.com/get-product
