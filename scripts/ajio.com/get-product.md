# Get AJIO product

Automatically get AJIO product on ajio.com. Get the full details of one AJIO product: price in Indian rupees, discount, description, images and stock for each size.

- Site: ajio.com
- Address: `reduck/ajio.com/get-product`
- Updated: 2026-12-27 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy, or to compare prices. Give the product's code or its link. You also get the other colours of the product, with their codes, and the stock level of each size. An unknown product fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ajio.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ajio.com/get-product
```

## Input

- `product` (string, required): The product code (e.g. 703537704_beige) or an ajio.com product link.
- `zipCode` (string, optional): An Indian pincode (6 digits, e.g. 110001), as typed in the product page's pincode box: the delivery line is then for that place.

## Output

- `url` (string, required)
- `code` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): The price without a coupon code.
- `sizes` (array, required)
- `currency` (string, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional): The coupon codes the page offers, one a line, each with its code, the price with it and its condition, in the page's words ("Use Code NEW30: Get it for ₹294. Get flat 30% off upto Rs.400."). price never includes them. Null when the page offers none.
- `images` (array, optional)
- `rating` (number | null, optional): Average stars out of 5. Null when no one rated it.
- `details` (array, optional)
- `category` (string | null, optional)
- `delivery` (string | null, optional): The delivery line for the pincode and the size of delivery_size ("Delivery by 30 Dec"). Null without a pincode, or when the size cannot be delivered there.
- `discount` (string | null, optional)
- `in_stock` (boolean, optional)
- `ships_to` (string | null, optional): The pincode the page shows its delivery line for. Null without a pincode: the page then names no place.
- `condition` (string | null, optional): Null: AJIO states no condition.
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The page's delivery line for the pincode ("Delivery by 30 Dec", "Selected size is not deliverable to 744301"). Null without a pincode: the page then shows no stock or delivery line; sizes gives the stock of each size.
- `review_count` (integer | null, optional): The count of ratings beside the rating, as a number (4.1K is 4100). Null when none.
- `delivery_size` (string | null, optional): The size the delivery line is for: the first size in stock.
- `shipping_price` (number | null, optional): Null: the page shows no delivery fee beside its delivery line.
- `delivery_method` (string | null, optional): The badge beside the delivery line (STANDARD).
- `review_count_text` (string | null, optional)

## FAQ

### What does "Get AJIO product" do?

Get one AJIO (ajio.com, India) product by its code (e.g. 703537704_beige, as Search AJIO products gives it) or its product link: name, brand, link, price and price before discount in Indian rupees, the coupon codes the page offers (each with the price it gives and its condition; price never includes them), discount, colour, category, description, details (fabric, fit…), images, rating and rating count, the other colours of the product with their codes, and every size with its SKU, price, stock level and whether it is in stock. Give an Indian pincode (6 digits) to get the page's delivery line for that place ("Delivery by 30 Dec", or that the size cannot be delivered there), for the first size in stock; without one, the page names no place and the delivery fields are null. AJIO delivers only within India and shows no delivery fee or condition: shipping price and condition are null. An unknown product fails with an error that says so.

### How do I automatically get AJIO product on ajio.com?

Ask an AI agent connected to Reduck to run reduck/ajio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/get-product

### Is there a ajio.com API to get AJIO product?

You do not need one. "Get AJIO product" drives the real ajio.com pages in a browser, so it works whether or not ajio.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, code, name, brand, color, price, sizes, colors, coupon, images, rating, details, category, currency, delivery, discount, in_stock, ships_to, condition, list_price, description, availability, review_count, delivery_size, shipping_price, delivery_method, review_count_text.

### Do I need to be logged in to ajio.com?

No. It only uses pages of ajio.com that are reachable without signing in.

### Does it change anything on ajio.com, or only read data?

It only reads. It looks things up on ajio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ajio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ajio.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ajio.com/get-product
