# Get a CDW product

Automatically get a CDW product on cdw.com. Get one product of CDW (cdw.com, US) from its link or its CDW product code (as search-products and list_deals return them): code, title, manufacturer part number, brand, category, the advertised price and the struck-through price before a discount in US dollars with the price label, the stock status and units in stock as the site records them, average rating and review count, the overview text, and every picture. A code with no product is refused.

- Site: cdw.com
- Address: `reduck/cdw.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cdw.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cdw.com/get-product
```

## Input

- `product` (string, required): The product link (https://www.cdw.com/product/<name>/<code>) or the CDW product code (CDW#).
- `zipCode` (string, optional): A US ZIP code: the delivery estimate is for delivery there. Without it, the site's default ZIP code.

## Output

- `url` (string, required)
- `product_code` (string, required)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The advertised price, in US dollars.
- `title` (string | null, optional)
- `coupon` (string | null, optional): The instant savings or rebate line the page shows beside the price, null when none.
- `images` (array, optional)
- `rating` (number | null, optional): Out of 5; null when the product has no review.
- `category` (string | null, optional)
- `currency` (string, optional)
- `delivery` (string | null, optional): The delivery line, for example Get it Mon, Jan 04, without the order countdown.
- `mfg_part` (string | null, optional)
- `overview` (string | null, optional)
- `ships_to` (string | null, optional): The place the page names for its delivery estimate, for example Est. delivery date for 60061.
- `condition` (string | null, optional): Null: the product page shows no condition.
- `list_price` (number | null, optional): The struck-through price, in US dollars, when the page shows one.
- `price_label` (string | null, optional): As written, for example Advertised Price.
- `subcategory` (string | null, optional)
- `availability` (string | null, optional): The stock line as the page writes it, for example In Stock (667 Units Available).
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional): As the site records it, for example In Stock.
- `shipping_price` (number | null, optional): Null: the product page shows no delivery price.
- `units_in_stock` (integer | null, optional)

## FAQ

### What does "Get a CDW product" do?

Get one product of CDW (cdw.com, US) from its link or its CDW product code (as search-products and list_deals return them): code, title, manufacturer part number, brand, category, the advertised price and the struck-through price before a discount in US dollars with the price label, the stock status and units in stock as the site records them, average rating and review count, the overview text, and every picture. A code with no product is refused.

### How do I automatically get a CDW product on cdw.com?

Ask an AI agent connected to Reduck to run reduck/cdw.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/get-product

### Is there a cdw.com API to get a CDW product?

You do not need one. "Get a CDW product" drives the real cdw.com pages in a browser, so it works whether or not cdw.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, brand, price, title, coupon, images, rating, category, currency, delivery, mfg_part, overview, ships_to, condition, list_price, price_label, subcategory, availability, product_code, review_count, stock_status, shipping_price, units_in_stock.

### Do I need to be logged in to cdw.com?

No. It only uses pages of cdw.com that are reachable without signing in.

### Does it change anything on cdw.com, or only read data?

It only reads. It looks things up on cdw.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cdw.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cdw.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cdw.com/get-product
