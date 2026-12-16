# Get Saks Fifth Avenue product

Automatically get Saks Fifth Avenue product on saksfifthavenue.com. Read one product of saksfifthavenue.com (the US store, prices in US dollars) from its URL or its id, as Search Saks Fifth Avenue products returns them: brand, name, price, price before a discount, badge, selected colour and the colours offered, pictures, breadcrumbs, the details text and bullet points, the shipping notes, the site's shipping offer line and the style code. Saks shows no rating, review or stock line on its product pages: those fields are null. A product that no longer exists is refused.

- Site: saksfifthavenue.com
- Address: `reduck/saksfifthavenue.com/get-product`
- Updated: 2026-12-14 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/saksfifthavenue.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/saksfifthavenue.com/get-product
```

## Input

- `id` (string, optional): The product id (for example 0400027366644), as id from Search Saks Fifth Avenue products. Give url or id.
- `url` (string, optional): A saksfifthavenue.com product page, as url from Search Saks Fifth Avenue products.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null: the page shows no rating.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): Null: the page shows no stock or delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives free shipping only on a condition (a code, a minimum).
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `colors` (array, optional)
- `details` (array, optional): The details section, one entry per paragraph or bullet, in the page's order.
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `style_code` (string | null, optional)
- `breadcrumbs` (array, optional)
- `shipping_notes` (array, optional)
- `shipping_offer` (string | null, optional): The offer line under the bag button, for example a free shipping code.
- `list_price_text` (string | null, optional)

## FAQ

### What does "Get Saks Fifth Avenue product" do?

Read one product of saksfifthavenue.com (the US store, prices in US dollars) from its URL or its id, as Search Saks Fifth Avenue products returns them: brand, name, price, price before a discount, badge, selected colour and the colours offered, pictures, breadcrumbs, the details text and bullet points, the shipping notes, the site's shipping offer line and the style code. Saks shows no rating, review or stock line on its product pages: those fields are null. A product that no longer exists is refused.

### How do I automatically get Saks Fifth Avenue product on saksfifthavenue.com?

Ask an AI agent connected to Reduck to run reduck/saksfifthavenue.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/saksfifthavenue.com/get-product

### Is there a saksfifthavenue.com API to get Saks Fifth Avenue product?

You do not need one. "Get Saks Fifth Avenue product" drives the real saksfifthavenue.com pages in a browser, so it works whether or not saksfifthavenue.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, badge, brand, color, price, colors, images, rating, details, currency, delivery, condition, list_price, price_text, style_code, breadcrumbs, availability, review_count, shipping_notes, shipping_offer, shipping_price, list_price_text.

### Do I need to be logged in to saksfifthavenue.com?

No. It only uses pages of saksfifthavenue.com that are reachable without signing in.

### Does it change anything on saksfifthavenue.com, or only read data?

It only reads. It looks things up on saksfifthavenue.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/saksfifthavenue.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/saksfifthavenue.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/saksfifthavenue.com/get-product
