# Get etrailer.com product

Automatically get etrailer.com product on etrailer.com. Read one etrailer.com product from its URL or its part number: name, brand, part number, price in USD, retail price when shown, all gallery pictures, stock line, delivery estimate and the ZIP code it is for, rating, review and question counts, breadcrumbs, and the reviews shown on the page. A product that no longer exists is refused with a not-found error.

- Site: etrailer.com
- Address: `reduck/etrailer.com/get-product`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/etrailer.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/etrailer.com/get-product
```

## Input

- `id` (string, optional): The etrailer part number (for example e86TV), when no URL is given.
- `url` (string, optional): The product page URL, as search-products returns it (https://www.etrailer.com/<Category>/<Brand>/<part>.html).
- `zipCode` (string, optional): A US ZIP code the delivery estimate is for. Omit for the ZIP the site picks.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `breadcrumbs` (array, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `question_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get etrailer.com product" do?

Read one etrailer.com product from its URL or its part number: name, brand, part number, price in USD, retail price when shown, all gallery pictures, stock line, delivery estimate and the ZIP code it is for, rating, review and question counts, breadcrumbs, and the reviews shown on the page. A product that no longer exists is refused with a not-found error.

### How do I automatically get etrailer.com product on etrailer.com?

Ask an AI agent connected to Reduck to run reduck/etrailer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etrailer.com/get-product

### Is there a etrailer.com API to get etrailer.com product?

You do not need one. "Get etrailer.com product" drives the real etrailer.com pages in a browser, so it works whether or not etrailer.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, brand, price, images, rating, reviews, category, currency, delivery, ships_to, condition, list_price, breadcrumbs, availability, review_count, question_count, shipping_price, list_price_label.

### Do I need to be logged in to etrailer.com?

No. It only uses pages of etrailer.com that are reachable without signing in.

### Does it change anything on etrailer.com, or only read data?

It only reads. It looks things up on etrailer.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/etrailer.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etrailer.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/etrailer.com/get-product
