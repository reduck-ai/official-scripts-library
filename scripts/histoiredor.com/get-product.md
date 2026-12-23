# Get Histoire d'Or product

Automatically get Histoire d'Or product on histoiredor.com. Read one product of the French store of Histoire d'Or (histoiredor.com) from its URL or its id (as Search Histoire d'Or products returns them): name, price in euros, price before a discount when the page shows one, pictures of its gallery, stock or delivery line, delivery, returns and click-and-collect lines, average rating and review count, selected options (colour, carat, ring size) and the colours offered, breadcrumb, brand and description. A link that leads to another product is refused.

- Site: histoiredor.com
- Address: `reduck/histoiredor.com/get-product`
- Updated: 2026-12-19 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/histoiredor.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/get-product
```

## Input

- `id` (string, optional): The product id (for example 40660087397R30), when no URL is given.
- `url` (string, optional): The product's page on histoiredor.com, as Search Histoire d'Or products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required): Null: the page states no condition.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives free delivery only from a minimum basket.
- `brand` (string | null, optional)
- `pickup` (string | null, optional)
- `colours` (array, optional)
- `options` (array, optional)
- `returns` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)

## FAQ

### What does "Get Histoire d'Or product" do?

Read one product of the French store of Histoire d'Or (histoiredor.com) from its URL or its id (as Search Histoire d'Or products returns them): name, price in euros, price before a discount when the page shows one, pictures of its gallery, stock or delivery line, delivery, returns and click-and-collect lines, average rating and review count, selected options (colour, carat, ring size) and the colours offered, breadcrumb, brand and description. A link that leads to another product is refused.

### How do I automatically get Histoire d'Or product on histoiredor.com?

Ask an AI agent connected to Reduck to run reduck/histoiredor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/get-product

### Is there a histoiredor.com API to get Histoire d'Or product?

You do not need one. "Get Histoire d'Or product" drives the real histoiredor.com pages in a browser, so it works whether or not histoiredor.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, images, pickup, rating, colours, options, returns, currency, delivery, condition, breadcrumb, list_price, price_text, description, availability, review_count, shipping_price.

### Do I need to be logged in to histoiredor.com?

No. It only uses pages of histoiredor.com that are reachable without signing in.

### Does it change anything on histoiredor.com, or only read data?

It only reads. It looks things up on histoiredor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/histoiredor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/histoiredor.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/histoiredor.com/get-product
