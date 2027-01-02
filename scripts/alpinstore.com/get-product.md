# Get Alpinstore product

Automatically get Alpinstore product on alpinstore.com. Read one Alpinstore product from its URL or its numeric id: name, brand, reference, price, struck-through price and discount badge, the currency, the gallery pictures, the sizes with the stock line of the selected one, the rating and review count, the delivery options with their price and dates for the delivery country the page names, and that country. A link that opens another product or no product throws an error.

- Site: alpinstore.com
- Address: `reduck/alpinstore.com/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/alpinstore.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/alpinstore.com/get-product
```

## Input

- `id` (string, optional): The product id, as search-products gives it. Used when url is not given.
- `url` (string, optional): The product page URL, as search-products gives it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `list_price` (number | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `savings` (string | null, optional)
- `discount` (string | null, optional)
- `reference` (string | null, optional)
- `price_text` (string | null, optional)
- `stock_note` (string | null, optional)
- `description` (string | null, optional)
- `selected_size` (string | null, optional)
- `list_price_text` (string | null, optional)
- `delivery_options` (array, optional)

## FAQ

### What does "Get Alpinstore product" do?

Read one Alpinstore product from its URL or its numeric id: name, brand, reference, price, struck-through price and discount badge, the currency, the gallery pictures, the sizes with the stock line of the selected one, the rating and review count, the delivery options with their price and dates for the delivery country the page names, and that country. A link that opens another product or no product throws an error.

### How do I automatically get Alpinstore product on alpinstore.com?

Ask an AI agent connected to Reduck to run reduck/alpinstore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinstore.com/get-product

### Is there a alpinstore.com API to get Alpinstore product?

You do not need one. "Get Alpinstore product" drives the real alpinstore.com pages in a browser, so it works whether or not alpinstore.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, sizes, coupon, images, rating, savings, currency, delivery, discount, ships_to, condition, reference, list_price, price_text, stock_note, description, availability, review_count, selected_size, shipping_price, list_price_text, delivery_options.

### Do I need to be logged in to alpinstore.com?

No. It only uses pages of alpinstore.com that are reachable without signing in.

### Does it change anything on alpinstore.com, or only read data?

It only reads. It looks things up on alpinstore.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/alpinstore.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/alpinstore.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/alpinstore.com/get-product
