# Get Canada Computers product

Automatically get Canada Computers product on canadacomputers.com. Read one product of canadacomputers.com from its URL or its product id (from Search Canada Computers products), optionally for a Canadian postal code to deliver to (the store delivers in Canada only): name, brand, part number, item code, UPC, price in CAD, the saving the page states, what lowers the price (a member deal, a coupon, buying several) with the prices by quantity, the open-box offer beside it, pictures, the delivery line (with its earliest date and postal code when one is given), the store pickup line (for the store the site picks from the browser's location), free shipping, rating, review count and the first page of reviews (5 a page). An unknown product fails with cause not_found; a postal code the store does not know, with cause unknown_place.

- Site: canadacomputers.com
- Address: `reduck/canadacomputers.com/get-product`
- Updated: 2026-12-28 (v7)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/canadacomputers.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/canadacomputers.com/get-product
```

## Input

- `id` (string, optional): The product id, as search results give it. Give url or id.
- `url` (string, optional): The product page URL, as search results give it.
- `zipCode` (string, optional): A Canadian postal code to deliver to (A1A 1A1), set as the site's place picker does. The store delivers in Canada only.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay without the coupon. The price of one item when the page lists prices by quantity.
- `coupon` (string | null, required): What the shopper must do to pay less than the price, and what it saves or costs then, in the page's words ("Member Deal: Login to save extra $100.00", "Qty 2-4 $5.09; Qty 5+ $4.19"). Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, null when nobody rated it.
- `reviews` (array, required)
- `currency` (string, required)
- `delivery` (string | null, required): The delivery box's dated line with its postal code when the page shows one ("Delivered as early as Mon, Dec 28 to H2X 1Y4"), else Free Shipping when the page shows it, else null.
- `ships_to` (string | null, required): The postal code the delivery box names. Null when it names none, as without zipCode.
- `condition` (string | null, required): Open Box when the page names an open-box item, else null.
- `list_price` (number | null, required): The price before a discount that the page strikes through beside the price. Null when it strikes none: for a reduced item the page usually writes only the saving (savings_text), and its data gives regular_price.
- `availability` (string | null, required): The delivery line when the item ships, else the pickup line when it can be picked up, else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when the page shows Free Shipping, else null.
- `upc` (string | null, optional)
- `brand` (string | null, optional)
- `category` (string | null, optional)
- `open_box` (object | null, optional)
- `item_code` (string | null, optional)
- `price_text` (string | null, optional)
- `part_number` (string | null, optional)
- `savings_text` (string | null, optional): The saving line under the price, as the page writes it ("SAVE $600.00"). Null when the page shows none.
- `regular_price` (number | null, optional): The price before the discount, as the page's product data gives it: the page writes only the saving (savings_text). Null when the data gives none, as for an item with no discount.
- `quantity_prices` (array, optional): The price of each item from a minimum quantity, when the page lists prices by quantity. Empty otherwise.
- `pickup_availability` (string | null, optional)
- `delivery_availability` (string | null, optional)

## FAQ

### What does "Get Canada Computers product" do?

Read one product of canadacomputers.com from its URL or its product id (from Search Canada Computers products), optionally for a Canadian postal code to deliver to (the store delivers in Canada only): name, brand, part number, item code, UPC, price in CAD, the saving the page states, what lowers the price (a member deal, a coupon, buying several) with the prices by quantity, the open-box offer beside it, pictures, the delivery line (with its earliest date and postal code when one is given), the store pickup line (for the store the site picks from the browser's location), free shipping, rating, review count and the first page of reviews (5 a page). An unknown product fails with cause not_found; a postal code the store does not know, with cause unknown_place.

### How do I automatically get Canada Computers product on canadacomputers.com?

Ask an AI agent connected to Reduck to run reduck/canadacomputers.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadacomputers.com/get-product

### Is there a canadacomputers.com API to get Canada Computers product?

You do not need one. "Get Canada Computers product" drives the real canadacomputers.com pages in a browser, so it works whether or not canadacomputers.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, upc, url, name, brand, price, coupon, images, rating, reviews, category, currency, delivery, open_box, ships_to, condition, item_code, list_price, price_text, part_number, availability, review_count, savings_text, regular_price, shipping_price, quantity_prices, pickup_availability, delivery_availability.

### Do I need to be logged in to canadacomputers.com?

No. It only uses pages of canadacomputers.com that are reachable without signing in.

### Does it change anything on canadacomputers.com, or only read data?

It only reads. It looks things up on canadacomputers.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/canadacomputers.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/canadacomputers.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/canadacomputers.com/get-product
