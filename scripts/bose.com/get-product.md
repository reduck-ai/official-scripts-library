# Get Bose US product

Automatically get Bose US product on bose.com. Read one product of Bose's US store (bose.com) from its URL or its product id (e.g. QCUH2-HEADPHONEARN, or a SET-... bundle). Returns name, product and variant ids, URL, the price and price before the discount in USD, the deal label, the coupon the page shows with its conditions (such as 10% off a first purchase), stock, condition (Refurbished), shipping price, rating and review count, breadcrumb, pictures, color options, description, the specification table, and the reviews the page shows (the rest have pages of their own). With a US ZIP code, also the delivery date to it. An unknown id, or a link that lands on another product, is refused.

- Site: bose.com
- Address: `reduck/bose.com/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bose.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bose.com/get-product
```

## Input

- `url` (string, optional): Product page on www.bose.com, e.g. a url from search-products or list_deals (it can carry a color).
- `zipCode` (string, optional): US ZIP code to deliver to. The store gives a delivery date only for a ZIP code.
- `product_id` (string, optional): Bose product id, e.g. QCUH2-HEADPHONEARN or SET-QCH-CUSHIONKIT. Give url or product_id.

## Output

- `url` (string, required): The product page read.
- `name` (string | null, required)
- `price` (number | null, required): Current price shown, in USD, without the coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words, with its condition, for example "Get 10% off your first purchase! For new My Bose members only (first purchase). ...". Several are separated by " | ". Null when the page shows none, or only one whose terms exclude the product (refurbished, aviation).
- `images` (array, required): Pictures of the gallery, in page order.
- `rating` (number | null, required): Average stars out of 5.
- `options` (array, required): The variant pickers (Color). Empty when the product has none.
- `reviews` (array, required): The reviews the page shows (a few; the others are on their own pages).
- `currency` (string | null, required): USD.
- `in_stock` (boolean, required): True when the page offers Add to Cart for the variant shown.
- `requested` (string, required): The url or product_id passed in.
- `attributes` (object, required): Rows of the specification table, name to value.
- `list_price` (number | null, required): Crossed-out price shown, in USD. Null when not reduced.
- `product_id` (string | null, required): Bose product id of the page.
- `variant_id` (string | null, required): Id of the variant the page shows.
- `review_count` (integer | null, required)
- `delivery` (string | null, optional): The delivery line, in the page's words: the date for the zipCode given, else the shipping line. Null when the page shows none.
- `ships_to` (string | null, optional): The ZIP code the page names for its delivery date. Null when it names none.
- `condition` (string | null, optional): Refurbished, in the page's word. Null when it shows none.
- `breadcrumb` (array, optional): Category path of the page.
- `deal_label` (string | null, optional): The deal message next to the price, e.g. "Save $100". Null when none.
- `price_text` (string | null, optional): Current price as the page writes it.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the variant shown ("Out of Stock"), else the delivery date line. Null when the page shows neither: see in_stock.
- `shipping_price` (number | null, optional): 0 when the page says shipping is complimentary for this price. Null when it shows no shipping price.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Bose US product" do?

Read one product of Bose's US store (bose.com) from its URL or its product id (e.g. QCUH2-HEADPHONEARN, or a SET-... bundle). Returns name, product and variant ids, URL, the price and price before the discount in USD, the deal label, the coupon the page shows with its conditions (such as 10% off a first purchase), stock, condition (Refurbished), shipping price, rating and review count, breadcrumb, pictures, color options, description, the specification table, and the reviews the page shows (the rest have pages of their own). With a US ZIP code, also the delivery date to it. An unknown id, or a link that lands on another product, is refused.

### How do I automatically get Bose US product on bose.com?

Ask an AI agent connected to Reduck to run reduck/bose.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/get-product

### Is there a bose.com API to get Bose US product?

You do not need one. "Get Bose US product" drives the real bose.com pages in a browser, so it works whether or not bose.com offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, product_id.

### What does it return?

It returns url, name, price, coupon, images, rating, options, reviews, currency, delivery, in_stock, ships_to, condition, requested, attributes, breadcrumb, deal_label, list_price, price_text, product_id, variant_id, description, availability, review_count, shipping_price, list_price_text.

### Do I need to be logged in to bose.com?

No. It only uses pages of bose.com that are reachable without signing in.

### Does it change anything on bose.com, or only read data?

It only reads. It looks things up on bose.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bose.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bose.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bose.com/get-product
