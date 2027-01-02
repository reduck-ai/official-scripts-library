# Get Cricket Wireless product

Automatically get Cricket Wireless product on cricketwireless.com. Read one Cricket Wireless phone or device page from its URL (as search-products and list_deals return it): SKU, name, brand, OS, device type, the price the page shows first with its terms as Cricket writes them, the original price, the offer the price comes with, the customer and account type that price is for (by default a new customer bringing a number), availability (the stock line of the selected color, else the delivery line) and stock status, the delivery line and its price, the condition of a certified pre-owned phone, the capacity and color options with the SKU and URL of each, the pictures, the spec rows and the feature lines. Cricket's prices change with the customer type, the account type and the offer: the page's first view is returned. Cricket shows no rating or review and names no delivery place, so rating, review_count and ships_to are null. A URL that has no product page, or that leads to another product, is refused.

- Site: cricketwireless.com
- Address: `reduck/cricketwireless.com/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cricketwireless.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/get-product
```

## Input

- `url` (string, required): The product page, for example https://www.cricketwireless.com/shop/smartphones/apple-iphone-17e-256gb-soft-pink, as search-products or list_deals return it.

## Output

- `sku` (string, required): Cricket's SKU of the phone in the selected capacity and color.
- `url` (string, required): The page read.
- `name` (string | null, required)
- `price` (number | null, required): The price the page shows first, in USD. It includes the offer when offer.selected is true, and holds under price_terms.
- `specs` (object, required): The spec rows of the page, by name.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: the text of an offer whose box is not ticked. Null when the page shows none, or when its offer is already ticked and so included in price (see offer).
- `images` (array, required)
- `options` (array, required)
- `currency` (string | null, required): USD; null when price is null.
- `features` (array, required): The lines of the Features section.
- `requested_url` (string, required)
- `os` (string | null, optional)
- `brand` (string | null, optional)
- `offer` (object | null, optional): The offer beside the price, when the page shows one.
- `rating` (number | null, optional): Null: Cricket shows no rating.
- `delivery` (string | null, optional): The delivery line, as the page writes it, for example Free 2-business day shipping. The page shows it for a phone that is out of stock too.
- `ships_to` (string | null, optional): Null: Cricket names no delivery place. Its delivery is one promise for the United States.
- `condition` (string | null, optional): For example Certified Pre-Owned. Null when the page shows none.
- `line_type` (string | null, optional): As Cricket codes it: portin when bringing a number.
- `list_price` (number | null, optional): The original price in USD, as the page's terms give it.
- `price_text` (string | null, optional)
- `device_type` (string | null, optional): For example smartphone.
- `price_terms` (string | null, optional): The terms under the price, as the page writes them.
- `account_type` (string | null, optional): The account type selected on the page, as it writes it.
- `availability` (string | null, optional): The stock line of the selected color, as the page writes it (Sorry, Soft Pink is out of stock., Hurry! Only 3 left in stock.). When it shows none, its delivery line. Null when the stock could not be read.
- `review_count` (integer | null, optional): Null: Cricket shows no review.
- `stock_status` (string | null, optional): Cricket's online stock level for this SKU: for example in_stock, limited_quantity, out_of_stock.
- `customer_type` (string | null, optional): The customer type the price is for, as Cricket codes it (newCustomer).
- `shipping_price` (number | null, optional): In USD: 0 when the page says shipping is free. Null when it shows no shipping price.

## FAQ

### What does "Get Cricket Wireless product" do?

Read one Cricket Wireless phone or device page from its URL (as search-products and list_deals return it): SKU, name, brand, OS, device type, the price the page shows first with its terms as Cricket writes them, the original price, the offer the price comes with, the customer and account type that price is for (by default a new customer bringing a number), availability (the stock line of the selected color, else the delivery line) and stock status, the delivery line and its price, the condition of a certified pre-owned phone, the capacity and color options with the SKU and URL of each, the pictures, the spec rows and the feature lines. Cricket's prices change with the customer type, the account type and the offer: the page's first view is returned. Cricket shows no rating or review and names no delivery place, so rating, review_count and ships_to are null. A URL that has no product page, or that leads to another product, is refused.

### How do I automatically get Cricket Wireless product on cricketwireless.com?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/get-product

### Is there a cricketwireless.com API to get Cricket Wireless product?

You do not need one. "Get Cricket Wireless product" drives the real cricketwireless.com pages in a browser, so it works whether or not cricketwireless.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns os, sku, url, name, brand, offer, price, specs, coupon, images, rating, options, currency, delivery, features, ships_to, condition, line_type, list_price, price_text, device_type, price_terms, account_type, availability, review_count, stock_status, customer_type, requested_url, shipping_price.

### Do I need to be logged in to cricketwireless.com?

No. It only uses pages of cricketwireless.com that are reachable without signing in.

### Does it change anything on cricketwireless.com, or only read data?

It only reads. It looks things up on cricketwireless.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cricketwireless.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cricketwireless.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cricketwireless.com/get-product
