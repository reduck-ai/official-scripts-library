# Get Derimod product

Automatically get Derimod product on derimod.com.tr. Read one product of derimod.com.tr (Turkey: leather jackets, shoes, bags, accessories) from its link or its handle: name, brand, product code, price to pay, shelf price and price before the discount in Turkish lira, coupons, campaigns, pictures, sizes with their stock, the other colours with their links, shipping date and free shipping line, breadcrumbs, features, attributes and description. When the page shows a discounted price in the cart (Sepette İndirimli), price is that price, price_label says so and shelf_price is the price before it. availability is the stock line of the selected size when few are left (SON: 3), else the shipping line; in_stock is false when every size is sold out, though the page still shows its shipping line. shipping_price is null, as the page gives only the basket from which shipping is free. The shop shows no ratings or reviews and names no delivery place. Texts are in Turkish, or in English for a link of the English site or with language en. A product that no longer exists is refused.

- Site: derimod.com.tr
- Address: `reduck/derimod.com.tr/get-product`
- Updated: 2026-12-26 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/derimod.com.tr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/derimod.com.tr/get-product
```

## Input

- `url` (string, optional): The product's link on derimod.com.tr, as Search Derimod products gives it. A link with ?variant= opens that size.
- `handle` (string, optional): The product's handle, the last part of its link. Used when url is not given.
- `language` (string, optional): The language of the site for a handle: Turkish or English. A url keeps its own.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `id` (string, optional)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `handle` (string, optional)
- `rating` (number | null, optional)
- `coupons` (array, optional)
- `delivery` (string | null, optional)
- `features` (array, optional)
- `in_stock` (boolean, optional)
- `ships_to` (string | null, optional)
- `campaigns` (array, optional)
- `condition` (string | null, optional)
- `attributes` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `button_text` (string | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional)
- `shelf_price` (number | null, optional)
- `availability` (string | null, optional)
- `product_code` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Derimod product" do?

Read one product of derimod.com.tr (Turkey: leather jackets, shoes, bags, accessories) from its link or its handle: name, brand, product code, price to pay, shelf price and price before the discount in Turkish lira, coupons, campaigns, pictures, sizes with their stock, the other colours with their links, shipping date and free shipping line, breadcrumbs, features, attributes and description. When the page shows a discounted price in the cart (Sepette İndirimli), price is that price, price_label says so and shelf_price is the price before it. availability is the stock line of the selected size when few are left (SON: 3), else the shipping line; in_stock is false when every size is sold out, though the page still shows its shipping line. shipping_price is null, as the page gives only the basket from which shipping is free. The shop shows no ratings or reviews and names no delivery place. Texts are in Turkish, or in English for a link of the English site or with language en. A product that no longer exists is refused.

### How do I automatically get Derimod product on derimod.com.tr?

Ask an AI agent connected to Reduck to run reduck/derimod.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/derimod.com.tr/get-product

### Is there a derimod.com.tr API to get Derimod product?

You do not need one. "Get Derimod product" drives the real derimod.com.tr pages in a browser, so it works whether or not derimod.com.tr offers an API for this.

### What information do I need to provide?

Optional: url, handle, language.

### What does it return?

It returns id, url, name, size, brand, color, price, sizes, colors, handle, images, rating, coupons, currency, delivery, features, in_stock, ships_to, campaigns, condition, attributes, list_price, price_text, breadcrumbs, button_text, description, price_label, shelf_price, availability, product_code, review_count, shipping_price, list_price_text.

### Do I need to be logged in to derimod.com.tr?

No. It only uses pages of derimod.com.tr that are reachable without signing in.

### Does it change anything on derimod.com.tr, or only read data?

It only reads. It looks things up on derimod.com.tr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/derimod.com.tr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/derimod.com.tr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/derimod.com.tr/get-product
