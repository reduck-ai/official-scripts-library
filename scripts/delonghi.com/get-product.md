# Get De'Longhi Germany product

Automatically get De'Longhi Germany product on delonghi.com. Read one product of De'Longhi's German store (delonghi.com/de-de) from its link, as search-products returns it: name, model, colour, price in euros and the crossed-out price when reduced, the lowest price of the last 30 days, promotions, gallery pictures, stock, whether it is a pre-order or back-order, the other colours with their links, the Feefo rating and review count when Feefo answers, EAN, short description and breadcrumbs. A link that no longer leads to a product fails with a clear error. The store delivers in Germany only and takes no postcode.

- Site: delonghi.com
- Address: `reduck/delonghi.com/get-product`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/delonghi.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/delonghi.com/get-product
```

## Input

- `url` (string, required): The product's link on delonghi.com/de-de, as url of search-products or list_deals.

## Output

- `url` (string, required)
- `name` (string, required): The product name and colour, as the page's title writes them.
- `price` (number | null, required)
- `images` (array, required)
- `currency` (string | null, required)
- `id` (string, optional)
- `ean` (string | null, optional)
- `sku` (string | null, optional)
- `rating` (number | null, optional): Average stars out of 5 from Feefo. Null when nobody rated it or Feefo did not answer.
- `colours` (array, optional)
- `delivery` (string | null, optional): Null: the product page shows no delivery line.
- `in_stock` (boolean | null, optional): Whether the store lets the product be ordered now.
- `preorder` (boolean, optional)
- `ships_to` (string | null, optional): Null: the German store delivers in Germany and names no place.
- `subtitle` (string | null, optional)
- `backorder` (boolean, optional)
- `condition` (string | null, optional): Null: the page states no condition apart from the name of a refurbished product.
- `full_name` (string | null, optional)
- `list_price` (number | null, optional)
- `promotions` (array, optional)
- `breadcrumbs` (array, optional)
- `stock_level` (integer | null, optional)
- `availability` (string | null, optional): Null: the page draws no stock or delivery line for the product; see in_stock and stock_level.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): Null: the product page shows no delivery price.
- `short_description` (string | null, optional)
- `lowest_price_30_days` (number | null, optional)

## FAQ

### What does "Get De'Longhi Germany product" do?

Read one product of De'Longhi's German store (delonghi.com/de-de) from its link, as search-products returns it: name, model, colour, price in euros and the crossed-out price when reduced, the lowest price of the last 30 days, promotions, gallery pictures, stock, whether it is a pre-order or back-order, the other colours with their links, the Feefo rating and review count when Feefo answers, EAN, short description and breadcrumbs. A link that no longer leads to a product fails with a clear error. The store delivers in Germany only and takes no postcode.

### How do I automatically get De'Longhi Germany product on delonghi.com?

Ask an AI agent connected to Reduck to run reduck/delonghi.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delonghi.com/get-product

### Is there a delonghi.com API to get De'Longhi Germany product?

You do not need one. "Get De'Longhi Germany product" drives the real delonghi.com pages in a browser, so it works whether or not delonghi.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, sku, url, name, price, images, rating, colours, currency, delivery, in_stock, preorder, ships_to, subtitle, backorder, condition, full_name, list_price, promotions, breadcrumbs, stock_level, availability, review_count, shipping_price, short_description, lowest_price_30_days.

### Do I need to be logged in to delonghi.com?

No. It only uses pages of delonghi.com that are reachable without signing in.

### Does it change anything on delonghi.com, or only read data?

It only reads. It looks things up on delonghi.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/delonghi.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/delonghi.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/delonghi.com/get-product
