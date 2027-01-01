# Get Acer US store product

Automatically get Acer US store product on acer.com. Read one product of the Acer US store (store.acer.com/en-us) from its URL or its part number (sku), as the store's search shows it: product id, part number, name, URL, pictures, price and regular price with the text the store shows, discount label, badge, stock, average rating and review count, main specifications, description, the offers shown with it (a saving on accessories bought together), and the shipping line that a few products have. The store shows no coupon or condition: these are null. A part number or URL the store does not find is refused. The full specification table is not returned; the reviews are in get-product-reviews.

- Site: acer.com
- Address: `reduck/acer.com/get-product`
- Updated: 2026-12-31 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/acer.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/acer.com/get-product
```

## Input

- `sku` (string, optional): The product's part number, for example UM.HX2AA.201 (sku of search-products). Give url or sku.
- `url` (string, optional): The product page URL on store.acer.com/en-us, for example the url of a search-products item.

## Output

- `url` (string, required)
- `sku` (string | null, optional)
- `name` (string | null, optional)
- `badge` (string | null, optional)
- `price` (number | null, optional)
- `specs` (array, optional)
- `coupon` (string | null, optional): The store shows no coupon on its products: null.
- `images` (array, optional)
- `rating` (number | null, optional): Null when no one rated it, or when the stars did not load.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The shipping line that some products show. Null for most.
- `ships_to` (string | null, optional): The store names no delivery place: null.
- `condition` (string | null, optional): The store shows none: null.
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `product_id` (string | null, optional)
- `description` (string | null, optional)
- `offers_text` (array, optional): In the store's words, for example a saving on accessories bought with it.
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional): 0 when the store says that shipping is free. Null for most products: the store gives no shipping price before the cart.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Acer US store product" do?

Read one product of the Acer US store (store.acer.com/en-us) from its URL or its part number (sku), as the store's search shows it: product id, part number, name, URL, pictures, price and regular price with the text the store shows, discount label, badge, stock, average rating and review count, main specifications, description, the offers shown with it (a saving on accessories bought together), and the shipping line that a few products have. The store shows no coupon or condition: these are null. A part number or URL the store does not find is refused. The full specification table is not returned; the reviews are in get-product-reviews.

### How do I automatically get Acer US store product on acer.com?

Ask an AI agent connected to Reduck to run reduck/acer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/get-product

### Is there a acer.com API to get Acer US store product?

You do not need one. "Get Acer US store product" drives the real acer.com pages in a browser, so it works whether or not acer.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, name, badge, price, specs, coupon, images, rating, currency, delivery, ships_to, condition, list_price, price_text, product_id, description, offers_text, availability, review_count, discount_label, shipping_price, list_price_text.

### Do I need to be logged in to acer.com?

No. It only uses pages of acer.com that are reachable without signing in.

### Does it change anything on acer.com, or only read data?

It only reads. It looks things up on acer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/acer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/acer.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/acer.com/get-product
