# Get Blivakker product

Automatically get Blivakker product on blivakker.no. Get one product of blivakker.no, Norway's beauty shop, from its link or its id: brand, name, price in NOK for one item, price before the discount, coupon (the member offer in the page's words, such as "Kjøp 2, få 25%", with its price and condition), member price, badges, online stock line ("Finnes online", "Utsolgt"), gallery pictures, average rating and review count, the reviews the page shows, its shade or size options, EAN, category path and description. A link or id that matches no product is refused.

- Site: blivakker.no
- Address: `reduck/blivakker.no/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blivakker.no/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blivakker.no/get-product
```

## Input

- `id` (string, optional): The product's id, as search-products gives it. Used when url is omitted.
- `url` (string, optional): The product's link on blivakker.no, as search-products gives it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): What one item costs without the coupon.
- `badges` (array, optional)
- `coupon` (string | null, optional): What to do to pay less than price, in the page's words: the member offer with its price and condition.
- `images` (array, optional)
- `pickup` (string | null, optional)
- `rating` (number | null, optional)
- `options` (array, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional)
- `availability` (string | null, optional)
- `member_price` (number | null, optional): The price each with the offer of coupon.
- `review_count` (integer | null, optional)
- `options_label` (string | null, optional)
- `regular_price` (number | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)
- `price_condition` (string | null, optional)

## FAQ

### What does "Get Blivakker product" do?

Get one product of blivakker.no, Norway's beauty shop, from its link or its id: brand, name, price in NOK for one item, price before the discount, coupon (the member offer in the page's words, such as "Kjøp 2, få 25%", with its price and condition), member price, badges, online stock line ("Finnes online", "Utsolgt"), gallery pictures, average rating and review count, the reviews the page shows, its shade or size options, EAN, category path and description. A link or id that matches no product is refused.

### How do I automatically get Blivakker product on blivakker.no?

Ask an AI agent connected to Reduck to run reduck/blivakker.no/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blivakker.no/get-product

### Is there a blivakker.no API to get Blivakker product?

You do not need one. "Get Blivakker product" drives the real blivakker.no pages in a browser, so it works whether or not blivakker.no offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, gtin, name, brand, price, badges, coupon, images, pickup, rating, options, reviews, currency, delivery, in_stock, ships_to, condition, categories, list_price, price_text, description, price_label, availability, member_price, review_count, options_label, regular_price, shipping_price, list_price_text, price_condition.

### Do I need to be logged in to blivakker.no?

No. It only uses pages of blivakker.no that are reachable without signing in.

### Does it change anything on blivakker.no, or only read data?

It only reads. It looks things up on blivakker.no and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blivakker.no/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blivakker.no/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blivakker.no/get-product
