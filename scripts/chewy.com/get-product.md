# Get a Chewy product

Automatically get a Chewy product on chewy.com. Read one Chewy (chewy.com) product from its URL or id: name, brand, price, list price and savings, Autoship price, stock and delivery lines, deals, pictures, rating with its distribution and count, the variants (size, flavor, color) with their own id, price and stock, highlights, specifications and breadcrumbs. Prices are in US dollars. When Chewy sends the link to another item of the same product, the item of the page it ends on is returned.

- Site: chewy.com
- Address: `reduck/chewy.com/get-product`
- Updated: 2026-12-30 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chewy.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chewy.com/get-product
```

## Input

- `id` (string, optional): The product id, the number after /dp/ in its URL (search-products returns it as id). Give url or id.
- `url` (string, optional): The product's page, as search-products returns it, e.g. https://www.chewy.com/kong-classic-dog-toy/dp/38485.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: the Autoship card of the buy box ("Autoship: $54.98 this order Save 35% (up to $20) today when you set up Autoship. $71.23 (-5%) future orders") and each promotion that asks for a code, joined by " · ". Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (null, required): Always null: signed out, Chewy names no delivery place, and its delivery line is one promise for the US.
- `condition` (null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `deals` (array, optional): The promotion lines of the buy box, as Chewy writes them.
- `savings` (string | null, optional): As the page writes it: "Save $2.03 (-13%)".
- `in_stock` (boolean, optional)
- `variants` (array, optional)
- `dimensions` (string | null, optional)
- `highlights` (array, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `product_name` (string | null, optional): The name of the product the variants belong to.
- `autoship_price` (number | null, optional)
- `price_per_unit` (string | null, optional)
- `questions_count` (integer | null, optional)
- `selected_options` (array, optional)
- `rating_distribution` (array, optional)

## FAQ

### What does "Get a Chewy product" do?

Read one Chewy (chewy.com) product from its URL or id: name, brand, price, list price and savings, Autoship price, stock and delivery lines, deals, pictures, rating with its distribution and count, the variants (size, flavor, color) with their own id, price and stock, highlights, specifications and breadcrumbs. Prices are in US dollars. When Chewy sends the link to another item of the same product, the item of the page it ends on is returned.

### How do I automatically get a Chewy product on chewy.com?

Ask an AI agent connected to Reduck to run reduck/chewy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chewy.com/get-product

### Is there a chewy.com API to get a Chewy product?

You do not need one. "Get a Chewy product" drives the real chewy.com pages in a browser, so it works whether or not chewy.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, gtin, name, brand, deals, price, coupon, images, rating, savings, currency, delivery, in_stock, ships_to, variants, condition, dimensions, highlights, list_price, breadcrumbs, description, availability, product_name, review_count, autoship_price, price_per_unit, shipping_price, questions_count, selected_options, rating_distribution.

### Do I need to be logged in to chewy.com?

No. It only uses pages of chewy.com that are reachable without signing in.

### Does it change anything on chewy.com, or only read data?

It only reads. It looks things up on chewy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chewy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chewy.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chewy.com/get-product
