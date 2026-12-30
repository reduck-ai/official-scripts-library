# Get BenQ US product

Automatically get BenQ US product on benq.com. Read one product of the BenQ US store (benq.com/en-us) from the URL of its page, as list_deals and search-products return it (its buy page works too). Returns its name, SKU, price and price before discount as the buy page shows them, availability (the stock message, else the buy button, for example "Add to Cart" or "Notify Me"), pictures, feature bullets, what is in the box, average rating and review count, and the first page of customer reviews (the 10 newest). A product the US store does not sell online is refused.

- Site: benq.com
- Address: `reduck/benq.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/benq.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/benq.com/get-product
```

## Input

- `url` (string, required): The URL of a benq.com/en-us product page, for example https://www.benq.com/en-us/monitor/creative-pro/pd2725u.html (from list_deals or search-products), or its buy page.

## Output

- `url` (string, required)
- `name` (string, required)
- `images` (array, required): The pictures of the gallery, main one first.
- `buy_url` (string, required): The page read.
- `reviews` (array, required): The first page of reviews, newest first.
- `sku` (string | null, optional)
- `price` (number | null, optional): The price to pay, in US dollars. Null when the page shows none.
- `coupon` (string | null, optional): What the shopper must do to pay less than price. Null: the buy page shows none.
- `rating` (number | null, optional): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line as the page writes it. Null: the buy page shows none.
- `features` (array, optional)
- `ships_to` (string | null, optional): The place the page names for delivery. Null: the page names none, its delivery is for the US.
- `condition` (string | null, optional)
- `in_the_box` (array, optional)
- `list_price` (number | null, optional): The struck-through price, in US dollars. Null when the page shows none.
- `price_text` (string | null, optional)
- `availability` (string | null, optional): The stock message, for example "This item is temporarily out of stock.", else the buy button, for example "Add to Cart".
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): What delivery adds to price. Null: the buy page shows no delivery price.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get BenQ US product" do?

Read one product of the BenQ US store (benq.com/en-us) from the URL of its page, as list_deals and search-products return it (its buy page works too). Returns its name, SKU, price and price before discount as the buy page shows them, availability (the stock message, else the buy button, for example "Add to Cart" or "Notify Me"), pictures, feature bullets, what is in the box, average rating and review count, and the first page of customer reviews (the 10 newest). A product the US store does not sell online is refused.

### How do I automatically get BenQ US product on benq.com?

Ask an AI agent connected to Reduck to run reduck/benq.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/get-product

### Is there a benq.com API to get BenQ US product?

You do not need one. "Get BenQ US product" drives the real benq.com pages in a browser, so it works whether or not benq.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, name, price, coupon, images, rating, buy_url, reviews, currency, delivery, features, ships_to, condition, in_the_box, list_price, price_text, availability, review_count, shipping_price, list_price_text.

### Do I need to be logged in to benq.com?

No. It only uses pages of benq.com that are reachable without signing in.

### Does it change anything on benq.com, or only read data?

It only reads. It looks things up on benq.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/benq.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/benq.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/benq.com/get-product
