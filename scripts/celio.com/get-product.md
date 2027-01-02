# Get a celio.com product

Automatically get a celio.com product on celio.com. Read one product page of celio.com (France) from its URL or its id: name, price and price before a discount in euros with the discount badge, pictures, rating and review count, brand, the selected colour and the other colours with their ids, sizes with whether each can be chosen, description and category path. Throws when the product does not exist.

- Site: celio.com
- Address: `reduck/celio.com/get-product`
- Updated: 2027-01-01 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/celio.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/celio.com/get-product
```

## Input

- `id` (string, optional): The product id (for example 1049929), when no URL is given.
- `url` (string, optional): The product's page on celio.com, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `discount_label` (string | null, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get a celio.com product" do?

Read one product page of celio.com (France) from its URL or its id: name, price and price before a discount in euros with the discount badge, pictures, rating and review count, brand, the selected colour and the other colours with their ids, sizes with whether each can be chosen, description and category path. Throws when the product does not exist.

### How do I automatically get a celio.com product on celio.com?

Ask an AI agent connected to Reduck to run reduck/celio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celio.com/get-product

### Is there a celio.com API to get a celio.com product?

You do not need one. "Get a celio.com product" drives the real celio.com pages in a browser, so it works whether or not celio.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, color, price, sizes, colors, coupon, images, rating, currency, delivery, ships_to, condition, list_price, breadcrumbs, description, availability, review_count, discount_label, shipping_price.

### Do I need to be logged in to celio.com?

No. It only uses pages of celio.com that are reachable without signing in.

### Does it change anything on celio.com, or only read data?

It only reads. It looks things up on celio.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/celio.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celio.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/celio.com/get-product
