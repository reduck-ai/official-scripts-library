# Get a Bever product

Automatically get a Bever product on bever.nl. Read one product of bever.nl, the Dutch outdoor shop, from its page link: name, brand, price and price before a discount for the selected colour, all colours with their prices, sizes with their stock, pictures, rating and review count, category path and description. A link without a colour reads the colour the page selects. A link to a product that no longer exists is refused.

- Site: bever.nl
- Address: `reduck/bever.nl/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bever.nl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bever.nl/get-product
```

## Input

- `url` (string, required): A bever.nl product link (https://www.bever.nl/p/...html), as search-products returns it; it may carry ?colour=.

## Output

- `url` (string, required)
- `name` (string, required)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `colour` (string | null, optional)
- `coupon` (string | null, optional): The promotion the page shows for this product, paid in the basket, in the page's words with its condition and end date ("2e halve prijs op geselecteerde Ayacucho- en Protest-pullies\nKorting wordt verrekend in de winkelmand. Geldig t/m 07-02-2027."). Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `colours` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `product_code` (string, optional)
- `review_count` (integer | null, optional)
- `category_path` (array, optional)
- `shipping_price` (number | null, optional)
- `discount_percentage` (number | null, optional)

## FAQ

### What does "Get a Bever product" do?

Read one product of bever.nl, the Dutch outdoor shop, from its page link: name, brand, price and price before a discount for the selected colour, all colours with their prices, sizes with their stock, pictures, rating and review count, category path and description. A link without a colour reads the colour the page selects. A link to a product that no longer exists is refused.

### How do I automatically get a Bever product on bever.nl?

Ask an AI agent connected to Reduck to run reduck/bever.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bever.nl/get-product

### Is there a bever.nl API to get a Bever product?

You do not need one. "Get a Bever product" drives the real bever.nl pages in a browser, so it works whether or not bever.nl offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, name, badge, brand, price, sizes, colour, coupon, images, rating, colours, currency, delivery, ships_to, condition, list_price, description, availability, product_code, review_count, category_path, shipping_price, discount_percentage.

### Do I need to be logged in to bever.nl?

No. It only uses pages of bever.nl that are reachable without signing in.

### Does it change anything on bever.nl, or only read data?

It only reads. It looks things up on bever.nl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bever.nl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bever.nl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bever.nl/get-product
