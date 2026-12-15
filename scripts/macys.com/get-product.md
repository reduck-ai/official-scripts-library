# Get Macy's product

Automatically get Macy's product on macys.com. Get the details of a Macy's product: price, deal, rating and every variant with its stock.

- Site: macys.com
- Address: `reduck/macys.com/get-product`
- Updated: 2026-12-15 (v10)
- Author: Reduck AI (reduck)

## About

Give it a product id or link. Use it to check a price, a deal or which color and size is in stock. You get the name, brand, description, prices in US dollars, the deal label and when the price ends, the rating, and each variant with its color, size, stock and price. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/macys.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/macys.com/get-product
```

## Input

- `product` (string, required): A Macy's product id (e.g. "17539687") or a product link with ?ID=, as returned by Search Macy's products.

## Output

- `id` (string, required)
- `url` (string, required): The product's page on macys.com.
- `name` (string | null, required): The product's full name as the page writes it.
- `currency` (string | null, required): ISO 4217 code of the currency of price, as the page states it (USD).
- `delivery` (string | null, required): The shipping line Macy's shows for the product, e.g. "Usually ships within 2 business days.". Null when its variants differ (see each variant's ship_message) or it states none.
- `variants` (array, required)
- `condition` (string | null, required): Null: Macy's states no condition on its products.
- `availability` (string | null, required): The product's stock line as Macy's states it, e.g. "In Stock". Null when it states none.
- `shipping_price` (number | null, required): Null: Macy's gives free shipping only with a minimum purchase (see free_shipping_messages), so the page shows no delivery price of its own.
- `brand` (string | null, optional)
- `price` (number | null, optional): The price to pay: the lowest current price the page shows first (the sale price when on sale, the low end of a range across variants). Null when the page shows no price.
- `images` (array, optional): Every picture of the product's gallery, for the color the page opens on, main one first.
- `rating` (number | null, optional)
- `bullets` (array, optional)
- `list_price` (number | null, optional): The regular or original price, when it is above price.
- `price_text` (string | null, optional): The prices as Macy's writes them, e.g. "$24.95 - $21.21".
- `price_type` (string | null, optional)
- `description` (string | null, optional)
- `max_quantity` (integer | null, optional)
- `review_count` (integer | null, optional)
- `shipping_message` (string | null, optional): e.g. "This item may only be shipped using Standard."
- `price_valid_until` (string | null, optional)
- `free_shipping_messages` (array, optional)

## FAQ

### What does "Get Macy's product" do?

Read one Macys.com product by id or link: name, brand, description, bullet points, price and regular price in US dollars, price text and deal label, when the price ends, rating, review count, the stock line, the shipping line and shipping messages, the most per order, every picture of its gallery, and every variant (UPC id and number, color, size, in stock, seller, ship message, price). Macy's serves only browsers in the United States: callers must run it there. When Macy's refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically get Macy's product on macys.com?

Ask an AI agent connected to Reduck to run reduck/macys.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/macys.com/get-product

### Is there a macys.com API to get Macy's product?

You do not need one. "Get Macy's product" drives the real macys.com pages in a browser, so it works whether or not macys.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, price, images, rating, bullets, currency, delivery, variants, condition, list_price, price_text, price_type, description, availability, max_quantity, review_count, shipping_price, shipping_message, price_valid_until, free_shipping_messages.

### Do I need to be logged in to macys.com?

No. It only uses pages of macys.com that are reachable without signing in.

### Does it change anything on macys.com, or only read data?

It only reads. It looks things up on macys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/macys.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/macys.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/macys.com/get-product
