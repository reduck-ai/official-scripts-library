# Get ALDI US product

Automatically get ALDI US product on aldi.us. Read one product of the ALDI US online store (aldi.us) by its product id or product link, at the delivery area and store the site gives this browser: name, brand, size, category path, description and detail sections (ingredients, warnings), price in US dollars, the regular price and the discount label when on sale ("20% off"), the sale note ("Price Drop Ends Soon"), unit price, the stock line ("Many in stock"), rating out of 5 and review count when someone rated it, and the gallery images. An id the store does not have fails with an error that says so.

- Site: aldi.us
- Address: `reduck/aldi.us/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aldi.us/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aldi.us/get-product
```

## Input

- `product` (string, required): An ALDI US product id (e.g. "16902710") or a product link containing /products/<id>, as Search ALDI US products returns.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `currency` (string, required)
- `productId` (string, required)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words ("Buy 2, save $1"), several joined by "; ". Null when the page shows none.
- `images` (array, optional)
- `itemId` (string | null, optional)
- `rating` (number | null, optional): Out of 5. Null when no one rated it.
- `details` (array, optional)
- `delivery` (string | null, optional): Null: the buy box shows no delivery line for the item.
- `ships_to` (string | null, optional): The delivery postal code the page's header names ("90001").
- `available` (boolean | null, optional)
- `condition` (string | null, optional): Always null: the site shows no item condition.
- `sale_note` (string | null, optional): The note under the price ("Price Drop Ends Soon").
- `deal_label` (string | null, optional): The discount the buy box shows ("20% off").
- `list_price` (number | null, optional): The struck-through price, when on sale.
- `price_text` (string | null, optional)
- `store_name` (string | null, optional): The ALDI store the page prices from.
- `description` (string | null, optional)
- `stock_level` (string | null, optional)
- `availability` (string | null, optional): The stock line in the site's words ("Many in stock", "Out of stock"). Null when the page shows none.
- `review_count` (integer | null, optional)
- `category_path` (array, optional)
- `shipping_price` (number | null, optional): Null: the product page shows no delivery fee for the item.
- `unit_price_text` (string | null, optional)

## FAQ

### What does "Get ALDI US product" do?

Read one product of the ALDI US online store (aldi.us) by its product id or product link, at the delivery area and store the site gives this browser: name, brand, size, category path, description and detail sections (ingredients, warnings), price in US dollars, the regular price and the discount label when on sale ("20% off"), the sale note ("Price Drop Ends Soon"), unit price, the stock line ("Many in stock"), rating out of 5 and review count when someone rated it, and the gallery images. An id the store does not have fails with an error that says so.

### How do I automatically get ALDI US product on aldi.us?

Ask an AI agent connected to Reduck to run reduck/aldi.us/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aldi.us/get-product

### Is there a aldi.us API to get ALDI US product?

You do not need one. "Get ALDI US product" drives the real aldi.us pages in a browser, so it works whether or not aldi.us offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, name, size, brand, price, coupon, images, itemId, rating, details, currency, delivery, ships_to, available, condition, productId, sale_note, deal_label, list_price, price_text, store_name, description, stock_level, availability, review_count, category_path, shipping_price, unit_price_text.

### Do I need to be logged in to aldi.us?

No. It only uses pages of aldi.us that are reachable without signing in.

### Does it change anything on aldi.us, or only read data?

It only reads. It looks things up on aldi.us and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aldi.us/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aldi.us/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aldi.us/get-product
