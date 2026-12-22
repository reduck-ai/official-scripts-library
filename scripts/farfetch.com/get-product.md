# Get Farfetch product

Automatically get Farfetch product on farfetch.com. Read one product of Farfetch's French store (in French, prices in EUR) from its id or the URL of its page: name, brand, price, list price and discount when reduced, currency, the pictures of the gallery, label (such as Pre-Owned or the new-season label), condition of a pre-owned item, color, description, highlights, composition, every size with whether it can be bought and its own price, the stock line when the page shows one, the stock quantity, and the delivery lines with their dates. Farfetch shows no ratings or reviews, and no delivery price on a product page. A product that is gone fails with cause not_found.

- Site: farfetch.com
- Address: `reduck/farfetch.com/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/farfetch.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/farfetch.com/get-product
```

## Input

- `product` (string, required): The product's id ("32323430") or the URL of its page on farfetch.com, from Search Farfetch products.

## Output

- `id` (string, required): Farfetch's product id.
- `url` (string, required): The product's page, as the site addresses it.
- `name` (string, required): The product's name, as the page writes it under the brand.
- `price` (number | null, required): The price the page shows, discount included: that of the first size when sizes have different prices.
- `images` (array, required): The pictures of the gallery, main one first, 1000 px wide.
- `rating` (number | null, required): Null: Farfetch shows no ratings.
- `currency` (string | null, required): ISO 4217 code of the prices (EUR on the French store).
- `delivery` (string | null, required): The delivery line of the page, in its words, with its dates: the FIRST line ("FIRST - Livraison mercredi 23 déc."), else the estimated date range, else the first option the box lists ("Livraison standard 23–30 déc."). Null when the page shows none.
- `condition` (string | null, required): The condition of a pre-owned item, in the page's words. Null for a new item.
- `requested` (string, required): The id or URL passed in.
- `availability` (string | null, required): The stock line, else the delivery line, in the page's words. Null when the page shows neither.
- `review_count` (integer | null, required): Null: Farfetch shows no reviews.
- `shipping_price` (number | null, required): Null: the page gives no delivery price, only free delivery above an order amount.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `label` (string | null, optional): The label above the brand, in the page's words ("Pre-Owned", "Nouvelle collection"). Null when the page shows none.
- `sizes` (array, optional): Each size the page offers, with whether it can be bought and its own price.
- `stock` (string | null, optional): The stock line the page shows when stock is low ("Dernier article - commandez vite !"). Null when it shows none.
- `highlights` (array, optional): The points of the product's details.
- `list_price` (number | null, optional): The struck-through price before the discount. Null when the page shows no discount.
- `price_text` (string | null, optional): The price as the page writes it.
- `composition` (string | null, optional)
- `description` (string | null, optional)
- `taxes_label` (string | null, optional): The taxes line beside the price, in the page's words ("TVA incluse").
- `stock_quantity` (integer | null, optional): The number of pieces in stock that the site's data gives. The page shows it only when it is low.
- `delivery_options` (array, optional): Each delivery line the page lists, in its words ("Livraison standard 23–30 déc.", "Livraison Express 22–28 déc."). Empty when it shows none.
- `discount_percent` (number | null, optional): The discount the page shows, in percent (25 for "-25%"). Null when there is none.

## FAQ

### What does "Get Farfetch product" do?

Read one product of Farfetch's French store (in French, prices in EUR) from its id or the URL of its page: name, brand, price, list price and discount when reduced, currency, the pictures of the gallery, label (such as Pre-Owned or the new-season label), condition of a pre-owned item, color, description, highlights, composition, every size with whether it can be bought and its own price, the stock line when the page shows one, the stock quantity, and the delivery lines with their dates. Farfetch shows no ratings or reviews, and no delivery price on a product page. A product that is gone fails with cause not_found.

### How do I automatically get Farfetch product on farfetch.com?

Ask an AI agent connected to Reduck to run reduck/farfetch.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farfetch.com/get-product

### Is there a farfetch.com API to get Farfetch product?

You do not need one. "Get Farfetch product" drives the real farfetch.com pages in a browser, so it works whether or not farfetch.com offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, url, name, brand, color, label, price, sizes, stock, images, rating, currency, delivery, condition, requested, highlights, list_price, price_text, composition, description, taxes_label, availability, review_count, shipping_price, stock_quantity, delivery_options, discount_percent.

### Do I need to be logged in to farfetch.com?

No. It only uses pages of farfetch.com that are reachable without signing in.

### Does it change anything on farfetch.com, or only read data?

It only reads. It looks things up on farfetch.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/farfetch.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/farfetch.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/farfetch.com/get-product
