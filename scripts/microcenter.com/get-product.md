# Get a Micro Center product

Automatically get a Micro Center product on microcenter.com. Get the details of one Micro Center product at one store: price, stock, rating and category.

- Site: microcenter.com
- Address: `reduck/microcenter.com/get-product`
- Updated: 2026-12-12 (v4)
- Author: Reduck AI (reduck)

## About

Use it to check the price and stock of a product before you go to a store. Prices and stock change from store to store: give a store number, or it uses the web store that ships items. You get the name, brand, SKU, part number, price, stock text and images. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/microcenter.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/microcenter.com/get-product
```

## Input

- `url` (string, optional): Micro Center product link (https://www.microcenter.com/product/<id>/<name>), as Search Micro Center products returns it.
- `store_id` (string, optional): Micro Center store whose price and stock to show, three digits from the site's store picker, for example 081 (Fairfax, VA). Omit for the web store 029 (shippable items).
- `product_id` (string, optional): Micro Center product id (product_id of Search Micro Center products). Used when no url is given.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `product_id` (string, required)
- `mpn` (string | null, optional): Manufacturer part number.
- `sku` (string | null, optional): Micro Center SKU number.
- `brand` (string | null, optional)
- `price` (number | null, optional): Price to pay in US dollars at the store, without a membership.
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional): The currency of price, as a code: USD. Null when price is null.
- `delivery` (string | null, optional): The delivery date the page shows for shipping, as Micro Center writes it, for example "Fastest Delivery Dec, 18". Null when the store does not ship the item.
- `store_id` (string | null, optional): The store whose price and stock are shown.
- `condition` (string | null, optional): The state of the product, for example Refurbished. Null for a new product.
- `categories` (array, optional)
- `store_name` (string | null, optional)
- `availability` (string | null, optional): Stock or shipping text the store shows, for example "25+ NEW IN STOCK at Fairfax Store".
- `review_count` (integer | null, optional)
- `stock_status` (string | null, optional): Availability as the page data gives it, for example InStock or OutOfStock.
- `shipping_price` (number | null, optional): Null: Micro Center shows no delivery price before the cart.
- `availability_text` (string | null, optional): The same text as availability.

## FAQ

### What does "Get a Micro Center product" do?

Get one Micro Center (microcenter.com) product by its link or product id, at one store: name, brand, SKU, manufacturer part number, price, currency, condition, the stock line (availability) and the delivery line the store shows, rating and review count when the page gives them, category path and images, plus the store the prices are for. Prices and stock depend on the store: pass store_id (three digits from the site's store picker, for example 081 for Fairfax, VA, or 029 for the web store, shippable items) or omit it for the store Micro Center sets for a new guest. An unknown product id or a link that Micro Center answers with another page fails with an error that says so.

### How do I automatically get a Micro Center product on microcenter.com?

Ask an AI agent connected to Reduck to run reduck/microcenter.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microcenter.com/get-product

### Is there a microcenter.com API to get a Micro Center product?

You do not need one. "Get a Micro Center product" drives the real microcenter.com pages in a browser, so it works whether or not microcenter.com offers an API for this.

### What information do I need to provide?

Optional: url, store_id, product_id.

### What does it return?

It returns mpn, sku, url, name, brand, price, images, rating, currency, delivery, store_id, condition, categories, product_id, store_name, availability, review_count, stock_status, shipping_price, availability_text.

### Do I need to be logged in to microcenter.com?

No. It only uses pages of microcenter.com that are reachable without signing in.

### Does it change anything on microcenter.com, or only read data?

It only reads. It looks things up on microcenter.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/microcenter.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/microcenter.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/microcenter.com/get-product
