# Get Intersport product

Automatically get Intersport product on intersport.fr. Get one colour of an Intersport France product, with its sizes and the stock of each size.

- Site: intersport.fr
- Address: `reduck/intersport.fr/get-product`
- Updated: 2026-12-23 (v7)
- Author: Reduck AI (reduck)

## About

Use it to check if your size is in stock before you buy. Give it the product link or code. It reads one colour of the product at a time. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/intersport.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/intersport.fr/get-product
```

## Input

- `product` (string, required): An intersport.fr product link (https://www.intersport.fr/...-p-<code>/) or a code from search-products.
- `zipCode` (string, optional): A French postcode (69002). Adds the Intersport stores near it, and whether each holds the product. It does not change the price: home delivery is the same everywhere in France.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5, as the page's review summary shows it. Null when nobody rated it.
- `stores` (array | null, required): The Intersport stores the site lists near zipCode, nearest first. Null without zipCode, and when the site did not let this run read them.
- `currency` (string, required)
- `delivery` (string | null, required): Null: the page shows its delivery lines only once a size is chosen.
- `ships_to` (string | null, required): The place the store picker is set to: postcode and town ("69002 Lyon"). Null without zipCode, as the page then names no place, and when the site did not let this run read its stores.
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required): The stock line of the page when the product cannot be ordered online ("PRODUIT ÉPUISÉ EN LIGNE"). Null when it can: the page shows its delivery lines only once a size is chosen, and sizes gives the stock of each. Also null when the site did not let this run read the product page.
- `review_count` (integer | null, required): The review count beside the rating ("2 avis" is 2). Null when the page shows none.
- `shipping_price` (number | null, required): Null: the page shows no delivery price for the product.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `gender` (string | null, optional)
- `category` (string | null, optional)
- `in_stock` (boolean, optional)
- `promotion` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `other_colors` (array, optional)
- `discount_percent` (number | null, optional)

## FAQ

### What does "Get Intersport product" do?

Read one intersport.fr product colour by its link or code: price, crossed-out price, pictures, sizes and their stock, rating and review count, and the out-of-stock line when it cannot be ordered online. With a French postcode, also the Intersport stores near it and whether each holds the product in one size at least.

### How do I automatically get Intersport product on intersport.fr?

Ask an AI agent connected to Reduck to run reduck/intersport.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.fr/get-product

### Is there a intersport.fr API to get Intersport product?

You do not need one. "Get Intersport product" drives the real intersport.fr pages in a browser, so it works whether or not intersport.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, url, name, brand, color, price, sizes, gender, images, rating, stores, category, currency, delivery, in_stock, ships_to, condition, promotion, list_price, description, availability, other_colors, review_count, shipping_price, discount_percent.

### Do I need to be logged in to intersport.fr?

No. It only uses pages of intersport.fr that are reachable without signing in.

### Does it change anything on intersport.fr, or only read data?

It only reads. It looks things up on intersport.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/intersport.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/intersport.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/intersport.fr/get-product
