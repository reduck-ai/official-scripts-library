# Get Philips US product

Automatically get Philips US product on usa.philips.com. Read one product of the Philips US store (usa.philips.com) from its URL or its model number (the url or sku of search-products and list_deals, for example HX9990/12): title, brand, category, description, pictures, key features, the price and the price before a discount in US dollars with the label the page gives it, the stock status and units in stock as the store's price answer gives them, the delivery time, whether it can be added to the cart, the other retailers the page links to with their stock flag, and the customer rating, review count and the reviews the page shows. A model number the store does not have is refused.

- Site: usa.philips.com
- Address: `reduck/usa.philips.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/usa.philips.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/get-product
```

## Input

- `sku` (string, optional): The model number, for example HX9990/12. Give url or sku.
- `url` (string, optional): The product page, for example https://www.usa.philips.com/c-p/HX9990_12/sonicare-9900-prestige-power-toothbrush-with-senseiq. Give url or sku.

## Output

- `sku` (string, required)
- `url` (string, required)
- `title` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): In USD.
- `images` (array, optional)
- `rating` (number | null, optional): Average customer rating out of 5.
- `reviews` (array, optional)
- `category` (string | null, optional)
- `currency` (string, optional)
- `features` (array, optional)
- `retailers` (array, optional)
- `list_price` (number | null, optional): In USD; null without a discount.
- `description` (string | null, optional)
- `availability` (string | null, optional): As the store gives it, for example IN_STOCK.
- `review_count` (integer | null, optional)
- `delivery_time` (string | null, optional)
- `stock_quantity` (integer | null, optional)
- `can_add_to_cart` (boolean, optional)
- `list_price_label` (string | null, optional): For example Suggested retail price.

## FAQ

### What does "Get Philips US product" do?

Read one product of the Philips US store (usa.philips.com) from its URL or its model number (the url or sku of search-products and list_deals, for example HX9990/12): title, brand, category, description, pictures, key features, the price and the price before a discount in US dollars with the label the page gives it, the stock status and units in stock as the store's price answer gives them, the delivery time, whether it can be added to the cart, the other retailers the page links to with their stock flag, and the customer rating, review count and the reviews the page shows. A model number the store does not have is refused.

### How do I automatically get Philips US product on usa.philips.com?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/get-product

### Is there a usa.philips.com API to get Philips US product?

You do not need one. "Get Philips US product" drives the real usa.philips.com pages in a browser, so it works whether or not usa.philips.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, brand, price, title, images, rating, reviews, category, currency, features, retailers, list_price, description, availability, review_count, delivery_time, stock_quantity, can_add_to_cart, list_price_label.

### Do I need to be logged in to usa.philips.com?

No. It only uses pages of usa.philips.com that are reachable without signing in.

### Does it change anything on usa.philips.com, or only read data?

It only reads. It looks things up on usa.philips.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/usa.philips.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/usa.philips.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/usa.philips.com/get-product
