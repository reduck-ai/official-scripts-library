# Get an ACE (ace.co.il) product

Automatically get an ACE (ace.co.il) product on ace.co.il. Read one product of ACE Israel (ace.co.il) from its link or its SKU: name, price in shekels, price before discount, badges, savings, deal end date, seller label, pictures, description, every delivery and pickup option with its time and cost, and its category path. Throws a not_found error when the site has no such product.

- Site: ace.co.il
- Address: `reduck/ace.co.il/get-product`
- Updated: 2026-12-26 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ace.co.il/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ace.co.il/get-product
```

## Input

- `id` (string, optional): The product's SKU, such as 4490972.
- `url` (string, optional): A product link such as https://www.ace.co.il/4490972, from search-products.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `savings` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `deal_ends` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `delivery_options` (array, optional)

## FAQ

### What does "Get an ACE (ace.co.il) product" do?

Read one product of ACE Israel (ace.co.il) from its link or its SKU: name, price in shekels, price before discount, badges, savings, deal end date, seller label, pictures, description, every delivery and pickup option with its time and cost, and its category path. Throws a not_found error when the site has no such product.

### How do I automatically get an ACE (ace.co.il) product on ace.co.il?

Ask an AI agent connected to Reduck to run reduck/ace.co.il/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ace.co.il/get-product

### Is there a ace.co.il API to get an ACE (ace.co.il) product?

You do not need one. "Get an ACE (ace.co.il) product" drives the real ace.co.il pages in a browser, so it works whether or not ace.co.il offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, price, badges, images, rating, seller, savings, currency, delivery, ships_to, condition, deal_ends, categories, list_price, description, availability, review_count, shipping_price, delivery_options.

### Do I need to be logged in to ace.co.il?

No. It only uses pages of ace.co.il that are reachable without signing in.

### Does it change anything on ace.co.il, or only read data?

It only reads. It looks things up on ace.co.il and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ace.co.il/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ace.co.il/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ace.co.il/get-product
