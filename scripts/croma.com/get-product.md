# Get Croma product

Automatically get Croma product on croma.com. Get one Croma product from its code or link: price in rupees, stock, rating, description and images.

- Site: croma.com
- Address: `reduck/croma.com/get-product`
- Updated: 2026-12-28 (v11)
- Author: Reduck AI (reduck)

## About

Use it to check a product on croma.com (India). You also get the brand, model, review count and categories. An unknown product fails with an error that says so. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/croma.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/croma.com/get-product
```

## Input

- `product` (string, required): The product's code (e.g. 318486, from Search Croma products) or a croma.com product link.
- `zipCode` (string, optional): The shopper's pincode in India (6 digits, e.g. 110001), as Croma's location picker takes it. Omit for Croma's default.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): The price the page shows, in rupees, taxes included. Null when it shows none.
- `currency` (string, required)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `coupon` (string | null, optional): The offers of the page's "Super Savings" block, in its words ("Buy & Get 2% off (Discount auto applied in cart)", "Yes Bank: Instant discount of 5% up to Rs.1000 ..."), joined by "; ". Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional): The average rating the page shows, out of 5. Null when no one rated the product.
- `delivery` (string | null, optional): The first delivery option of the page's delivery card, label and date in its words ("Standard home delivery - Will be delivered by tomorrow"). Null when it offers none.
- `in_stock` (boolean | null, optional): Whether Croma has it to deliver. False when the page says it is not available for the pincode.
- `ships_to` (string | null, optional): The title of the page's delivery card, which names the pincode it is for ("Delivery options for 110001"). Null when the page draws no delivery card.
- `condition` (string | null, optional): Null: Croma's product page states no condition (it sells new items).
- `categories` (array, optional)
- `list_price` (number | null, optional): The MRP the page strikes through beside the price. Null when it strikes none.
- `description` (string | null, optional)
- `availability` (string | null, optional): The first delivery or pickup line of the page's delivery card, in its words, or "Not Available for your pincode" when it says so. Null when the card shows none.
- `review_count` (number | null, optional): The number of ratings shown beside the rating ("58 Ratings & 31 Reviews" is 58).
- `shipping_price` (number | null, optional): Null: Croma's product page shows no delivery price.

## FAQ

### What does "Get Croma product" do?

Get one product of Croma (croma.com, India) by its code or product link: name, link, brand, model, price in rupees, whether it is in stock for delivery, rating and review count, description, images and categories. An unknown product fails with an error that says so.

### How do I automatically get Croma product on croma.com?

Ask an AI agent connected to Reduck to run reduck/croma.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/get-product

### Is there a croma.com API to get Croma product?

You do not need one. "Get Croma product" drives the real croma.com pages in a browser, so it works whether or not croma.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns sku, url, name, brand, model, price, coupon, images, rating, currency, delivery, in_stock, ships_to, condition, categories, list_price, description, availability, review_count, shipping_price.

### Do I need to be logged in to croma.com?

No. It only uses pages of croma.com that are reachable without signing in.

### Does it change anything on croma.com, or only read data?

It only reads. It looks things up on croma.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/croma.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/croma.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/croma.com/get-product
