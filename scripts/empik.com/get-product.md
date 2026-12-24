# Get Empik product

Automatically get Empik product on empik.com. Read one product of empik.com (Poland) from its URL or its id (p…): name, price in PLN, the regular price and the lowest price of the last 30 days when the page shows them, its badges, gallery pictures, rating and rating count, seller, shipping time, delivery line, store pickup line, other sellers, author or brand, publisher, categories and description. A link to a marketplace seller's offer, as search-products returns it, reads that seller's offer. A link that Empik sends to another product is refused with the product it went to.

- Site: empik.com
- Address: `reduck/empik.com/get-product`
- Updated: 2026-12-23 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/empik.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/empik.com/get-product
```

## Input

- `id` (string, optional): Empik's product id, e.g. p1521938243. Used when url is not given.
- `url` (string, optional): The product's URL on empik.com, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: Empik names no place for its delivery, which is one promise for Poland.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `pickup` (string | null, optional)
- `seller` (string | null, optional)
- `authors` (array, optional)
- `publisher` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `other_sellers` (string | null, optional)
- `list_price_label` (string | null, optional)
- `lowest_price_30_days` (number | null, optional)

## FAQ

### What does "Get Empik product" do?

Read one product of empik.com (Poland) from its URL or its id (p…): name, price in PLN, the regular price and the lowest price of the last 30 days when the page shows them, its badges, gallery pictures, rating and rating count, seller, shipping time, delivery line, store pickup line, other sellers, author or brand, publisher, categories and description. A link to a marketplace seller's offer, as search-products returns it, reads that seller's offer. A link that Empik sends to another product is refused with the product it went to.

### How do I automatically get Empik product on empik.com?

Ask an AI agent connected to Reduck to run reduck/empik.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/empik.com/get-product

### Is there a empik.com API to get Empik product?

You do not need one. "Get Empik product" drives the real empik.com pages in a browser, so it works whether or not empik.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, badges, images, pickup, rating, seller, authors, currency, delivery, ships_to, condition, publisher, categories, list_price, description, availability, review_count, other_sellers, shipping_price, list_price_label, lowest_price_30_days.

### Do I need to be logged in to empik.com?

No. It only uses pages of empik.com that are reachable without signing in.

### Does it change anything on empik.com, or only read data?

It only reads. It looks things up on empik.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/empik.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/empik.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/empik.com/get-product
