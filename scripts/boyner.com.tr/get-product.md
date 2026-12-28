# Get Boyner product

Automatically get Boyner product on boyner.com.tr. Get one product of boyner.com.tr (Turkey) from its link or its id: name, brand, price to pay and price before the discount in Turkish lira, the discount and campaign labels, coupons, seller and its rating, the other sellers, sizes with their stock, colours, pictures, rating and review count, the stock warning, the delivery line and whether delivery is free, description, attributes and breadcrumbs. A product that no longer exists is refused.

- Site: boyner.com.tr
- Address: `reduck/boyner.com.tr/get-product`
- Updated: 2026-12-27 (v5)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/boyner.com.tr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/boyner.com.tr/get-product
```

## Input

- `id` (string, optional): The product id, the number after -p- in its link (id of search-products).
- `url` (string, optional): The link of a Boyner product page, e.g. https://www.boyner.com.tr/...-p-16009765.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The first coupon of the page's Kupon box, in its words ("200 TL indirim, Alt Limit: 2.000 TL"): what the shopper collects to pay less than price. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional)
- `colors` (array, optional)
- `gender` (string | null, optional)
- `offers` (array, optional)
- `seller` (string | null, optional)
- `coupons` (array, optional)
- `category` (string | null, optional)
- `in_stock` (boolean, optional)
- `campaigns` (array, optional)
- `attributes` (array, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `store_pickup` (boolean, optional)
- `campaign_type` (string | null, optional): Boyner's kind of price, e.g. inBasketWithDiscount when the page shows the price in the basket (Sepette).
- `seller_rating` (number | null, optional): Out of 10.
- `discount_label` (string | null, optional)
- `favorite_count` (integer | null, optional)

## FAQ

### What does "Get Boyner product" do?

Get one product of boyner.com.tr (Turkey) from its link or its id: name, brand, price to pay and price before the discount in Turkish lira, the discount and campaign labels, coupons, seller and its rating, the other sellers, sizes with their stock, colours, pictures, rating and review count, the stock warning, the delivery line and whether delivery is free, description, attributes and breadcrumbs. A product that no longer exists is refused.

### How do I automatically get Boyner product on boyner.com.tr?

Ask an AI agent connected to Reduck to run reduck/boyner.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boyner.com.tr/get-product

### Is there a boyner.com.tr API to get Boyner product?

You do not need one. "Get Boyner product" drives the real boyner.com.tr pages in a browser, so it works whether or not boyner.com.tr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, sizes, badges, colors, coupon, gender, images, offers, rating, seller, coupons, category, currency, delivery, in_stock, ships_to, campaigns, condition, attributes, list_price, breadcrumbs, description, availability, review_count, store_pickup, campaign_type, seller_rating, discount_label, favorite_count, shipping_price.

### Do I need to be logged in to boyner.com.tr?

No. It only uses pages of boyner.com.tr that are reachable without signing in.

### Does it change anything on boyner.com.tr, or only read data?

It only reads. It looks things up on boyner.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/boyner.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/boyner.com.tr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/boyner.com.tr/get-product
