# Get Flipkart product

Automatically get Flipkart product on flipkart.com. Fetch one Flipkart India (flipkart.com) product page by its id (the product_id of Search Flipkart products) or its flipkart.com product link, optionally for a delivery pincode (zipCode, 6 digits). Returns its name, brand, price and maximum retail price in Indian rupees (INR) with the discount the page shows, pictures, colour, availability, rating with its count and count per star, written review count, condition (for a refurbished or used item), the delivery line and delivery price, ships_to (the pincode the page is for, null when none is set), the seller and its offer id (which Add a product to the Flipkart cart takes), Flipkart Assured, cash on delivery, return policy, description and the reviews the page shows. With a pincode, price, seller, stock and delivery are those Flipkart shows for it; without one, those a visitor with no pincode sees. Flipkart delivers in India only. Get Flipkart product reviews pages through all reviews. An unknown product id fails with an error that says so.

- Site: flipkart.com
- Address: `reduck/flipkart.com/get-product`
- Updated: 2026-12-20 (v8)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/flipkart.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/flipkart.com/get-product
```

## Input

- `product` (string, required): The Flipkart product id (16 letters and digits, the product_id of Search Flipkart products) or a flipkart.com product link with pid= in it.
- `zipCode` (string, optional): The delivery pincode (6 digits, for example 400001). Price, seller, stock and delivery are then those Flipkart shows for it.

## Output

- `url` (string, required): The product link, in the form this script takes.
- `name` (string, required)
- `price` (number | null, required): Selling price in rupees.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, null when nobody rated it.
- `reviews` (array, required): The reviews the page shows. Get Flipkart product reviews pages through all of them.
- `currency` (string | null, required): INR.
- `delivery` (string | null, required): The delivery line as the page writes it, for example "Delivery by Thursday, 17 Dec". Null when the page shows none.
- `ships_to` (string | null, required): The delivery location the page names: the pincode set with zipCode. Null when the page says "Location not set": its delivery line is then Flipkart's promise for India.
- `condition` (string | null, required): Refurbished or Used when the page sells the item so. Null for a new item: the page states no condition.
- `product_id` (string, required): The id of the product the page shows.
- `availability` (string | null, required): The delivery line when the product is in stock ("Delivery by Thursday, 17 Dec"), else Flipkart's stock state (OUT_OF_STOCK).
- `requested_id` (string, required): The product id the caller asked for.
- `review_count` (number | null, required): The number of ratings beside the rating.
- `shipping_price` (number | null, required): What the delivery line adds to price: 0 when it says Free. Null when the line shows no price.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `seller` (string | null, optional)
- `offer_id` (string | null, optional): The listing of the seller shown, which Add a product to the Flipkart cart takes.
- `page_url` (string, optional): The address the browser ended on.
- `list_price` (number | null, optional): Struck-through maximum retail price in rupees, null when none.
- `description` (string | null, optional)
- `return_policy` (string | null, optional)
- `cash_on_delivery` (boolean | null, optional)
- `discount_percent` (number | null, optional): The percent off the maximum retail price that the page shows beside the price.
- `flipkart_assured` (boolean | null, optional)
- `rating_breakdown` (array, optional)
- `availability_status` (string | null, optional): Flipkart's stock state, for example IN_STOCK.
- `written_review_count` (number | null, optional): The number of written reviews.

## FAQ

### What does "Get Flipkart product" do?

Fetch one Flipkart India (flipkart.com) product page by its id (the product_id of Search Flipkart products) or its flipkart.com product link, optionally for a delivery pincode (zipCode, 6 digits). Returns its name, brand, price and maximum retail price in Indian rupees (INR) with the discount the page shows, pictures, colour, availability, rating with its count and count per star, written review count, condition (for a refurbished or used item), the delivery line and delivery price, ships_to (the pincode the page is for, null when none is set), the seller and its offer id (which Add a product to the Flipkart cart takes), Flipkart Assured, cash on delivery, return policy, description and the reviews the page shows. With a pincode, price, seller, stock and delivery are those Flipkart shows for it; without one, those a visitor with no pincode sees. Flipkart delivers in India only. Get Flipkart product reviews pages through all reviews. An unknown product id fails with an error that says so.

### How do I automatically get Flipkart product on flipkart.com?

Ask an AI agent connected to Reduck to run reduck/flipkart.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flipkart.com/get-product

### Is there a flipkart.com API to get Flipkart product?

You do not need one. "Get Flipkart product" drives the real flipkart.com pages in a browser, so it works whether or not flipkart.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, brand, color, price, images, rating, seller, reviews, currency, delivery, offer_id, page_url, ships_to, condition, list_price, product_id, description, availability, requested_id, review_count, return_policy, shipping_price, cash_on_delivery, discount_percent, flipkart_assured, rating_breakdown, availability_status, written_review_count.

### Do I need to be logged in to flipkart.com?

No. It only uses pages of flipkart.com that are reachable without signing in.

### Does it change anything on flipkart.com, or only read data?

It only reads. It looks things up on flipkart.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/flipkart.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/flipkart.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/flipkart.com/get-product
