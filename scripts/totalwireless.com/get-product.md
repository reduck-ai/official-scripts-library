# Get Total Wireless product

Automatically get Total Wireless product on totalwireless.com. Read one product page of Total Wireless (totalwireless.com) from its URL, as totalwireless.com/search-products and totalwireless.com/list_deals return it (https://www.totalwireless.com/buy/phones/<slug>, /buy/accessories/<slug>), or its path (phones/<slug>). Returns the title, part number, brand, category, description, the lowest price the page announces and the pay-in-full price when it differs (USD), stock, every colour and storage with its part number, price and the purchase offers the page lists for it (a deal with a plan, financing, pay in full) as written, the spec rows, the key features, the pictures and the offer terms. Total Wireless shows no rating or review on its product pages. A URL outside totalwireless.com is refused; a product page the site answers with its error dialog fails with an error that says so.

- Site: totalwireless.com
- Address: `reduck/totalwireless.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/totalwireless.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/get-product
```

## Input

- `url` (string, required): The URL of the product page (https://www.totalwireless.com/buy/phones/<slug>), or its path after /buy/ (phones/<slug>, accessories/<slug>).

## Output

- `url` (string, required): The product page read.
- `specs` (object, required): The spec rows of the page, name to value.
- `title` (string | null, required): The name of the product.
- `images` (array, required): The pictures of the product, every colour.
- `variants` (array, required): Each colour and storage of the product.
- `product_id` (string, required): Total Wireless's part number of the product (the part class its colours share).
- `brand` (string | null, optional): The brand, null when the page names none.
- `price` (number | null, optional): The lowest price the page announces under the title ("From"), in USD; it can need a plan.
- `category` (string | null, optional): The category the page gives, for example Phones.
- `currency` (string | null, optional): USD.
- `in_stock` (boolean | null, optional): The availability the page declares, null when it declares none.
- `image_url` (string | null, optional): The first picture of the product.
- `list_price` (number | null, optional): The pay-in-full price of the product, in USD, when it differs from price; null otherwise.
- `price_text` (string | null, optional): The price under the title, as written.
- `description` (string | null, optional): The description of the product.
- `offer_terms` (string | null, optional): The terms of the current offer the page states, as written.
- `key_features` (array, optional): The highlighted features of the page.

## FAQ

### What does "Get Total Wireless product" do?

Read one product page of Total Wireless (totalwireless.com) from its URL, as totalwireless.com/search-products and totalwireless.com/list_deals return it (https://www.totalwireless.com/buy/phones/<slug>, /buy/accessories/<slug>), or its path (phones/<slug>). Returns the title, part number, brand, category, description, the lowest price the page announces and the pay-in-full price when it differs (USD), stock, every colour and storage with its part number, price and the purchase offers the page lists for it (a deal with a plan, financing, pay in full) as written, the spec rows, the key features, the pictures and the offer terms. Total Wireless shows no rating or review on its product pages. A URL outside totalwireless.com is refused; a product page the site answers with its error dialog fails with an error that says so.

### How do I automatically get Total Wireless product on totalwireless.com?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/get-product

### Is there a totalwireless.com API to get Total Wireless product?

You do not need one. "Get Total Wireless product" drives the real totalwireless.com pages in a browser, so it works whether or not totalwireless.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, brand, price, specs, title, images, category, currency, in_stock, variants, image_url, list_price, price_text, product_id, description, offer_terms, key_features.

### Do I need to be logged in to totalwireless.com?

No. It only uses pages of totalwireless.com that are reachable without signing in.

### Does it change anything on totalwireless.com, or only read data?

It only reads. It looks things up on totalwireless.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/totalwireless.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/totalwireless.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/totalwireless.com/get-product
