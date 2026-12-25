# Get Dis-Chem product

Automatically get Dis-Chem product on dischem.co.za. Fetch one product page of Dis-Chem (dischem.co.za), the South African pharmacy, health and beauty retailer, by its URL or its product ID. Returns name, brand, price in rand, list_price, price_note, promotions with their condition, stock line, delivery and click and collect lines, pictures, options with the price and pictures of each variant, description and attributes. price is the price the page shows. On a reduced product it is often the price for members of the site's Better Rewards programme, and a visitor who is not a member then pays list_price in the cart: price_note and the condition of each promotion give the page's words about it. shipping_price is null because the page shows no delivery price. The site shows no ratings and no reviews. A product that does not exist fails with a not_found error.

- Site: dischem.co.za
- Address: `reduck/dischem.co.za/get-product`
- Updated: 2026-12-24 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dischem.co.za/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dischem.co.za/get-product
```

## Input

- `product` (string, required): The product's URL on dischem.co.za, or its Dis-Chem product ID from a search, for example 169812.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: the site shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required)
- `list_price` (number | null, required): The struck-through price of a reduced product. Null when the product is not reduced.
- `price_note` (string | null, required): What the page says about who gets the price, for example "This is a Better Rewards product! Members will see discount at checkout." For a product with options, each variant has its own.
- `availability` (string | null, required)
- `review_count` (integer | null, required): Null: the site shows no reviews.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `credit` (string | null, optional)
- `pickup` (string | null, optional)
- `variants` (array, optional)
- `attributes` (object, optional)
- `promotions` (array | null, optional): Null when the promotion could not be read.
- `description` (string | null, optional)

## FAQ

### What does "Get Dis-Chem product" do?

Fetch one product page of Dis-Chem (dischem.co.za), the South African pharmacy, health and beauty retailer, by its URL or its product ID. Returns name, brand, price in rand, list_price, price_note, promotions with their condition, stock line, delivery and click and collect lines, pictures, options with the price and pictures of each variant, description and attributes. price is the price the page shows. On a reduced product it is often the price for members of the site's Better Rewards programme, and a visitor who is not a member then pays list_price in the cart: price_note and the condition of each promotion give the page's words about it. shipping_price is null because the page shows no delivery price. The site shows no ratings and no reviews. A product that does not exist fails with a not_found error.

### How do I automatically get Dis-Chem product on dischem.co.za?

Ask an AI agent connected to Reduck to run reduck/dischem.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dischem.co.za/get-product

### Is there a dischem.co.za API to get Dis-Chem product?

You do not need one. "Get Dis-Chem product" drives the real dischem.co.za pages in a browser, so it works whether or not dischem.co.za offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns id, sku, url, name, brand, price, credit, images, pickup, rating, currency, delivery, ships_to, variants, condition, attributes, list_price, price_note, promotions, description, availability, review_count, shipping_price.

### Do I need to be logged in to dischem.co.za?

No. It only uses pages of dischem.co.za that are reachable without signing in.

### Does it change anything on dischem.co.za, or only read data?

It only reads. It looks things up on dischem.co.za and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dischem.co.za/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dischem.co.za/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dischem.co.za/get-product
