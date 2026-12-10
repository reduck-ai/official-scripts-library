# Get deporvillage.de product

Automatically get deporvillage.de product on deporvillage.de. Get one deporvillage.de product by its URL or its SKU: title, brand, price and recommended price, stock, sizes with SKU and stock, pictures, description, categories, rating and the first reviews.

- Site: deporvillage.de
- Address: `reduck/deporvillage.de/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deporvillage.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/get-product
```

## Input

- `sku` (string, optional): The SKU of a model, e.g. "SKE-73690-WHT". The script finds it with the site's search. Give url or sku.
- `url` (string, optional): The product page, e.g. https://www.deporvillage.de/skechers-uno-stand-on-air-damen-sneaker-weiss, as search-products returns it. Give url or sku.

## Output

- `sku` (string, optional)
- `url` (string, optional)
- `tags` (array, optional)
- `brand` (string | null, optional)
- `flags` (array, optional): new, clearance, exclusive.
- `price` (number | null, optional): The sale price.
- `sizes` (array, optional): One entry for a product with no size, with an empty name.
- `stock` (string | null, optional): The stock level of the model as the site codes it, e.g. "FULL_STOCK", "ONE_STOCK", "NO_STOCK".
- `title` (string, optional)
- `images` (array, optional)
- `rating` (number | null, optional): The average rating, out of 5. Null when nobody rated the product.
- `reviews` (array, optional)
- `currency` (string | null, optional): ISO 4217 code.
- `categories` (array, optional): The breadcrumb of the product, from the top.
- `list_price` (number | null, optional): The recommended retail price ("Empfohlener Preis"), when the price is below it.
- `product_id` (string, optional)
- `returnable` (boolean, optional)
- `description` (string | null, optional): The product text as the site holds it: plain text with line breaks for some products, HTML for others.
- `rating_count` (number, optional)
- `review_count` (number, optional): The number of reviews; `reviews` holds the first ones, as the page shows them.
- `reviews_scope` (string | null, optional): "MODEL": the reviews are those of this color. The page also counts the reviews of the other colors apart.
- `expert_opinion` (string | null, optional): The short opinion of the site's team.
- `loyalty_points` (number | null, optional): The deporXperience points the purchase earns.

## FAQ

### What does "Get deporvillage.de product" do?

Get one deporvillage.de product by its URL or its SKU: title, brand, price and recommended price, stock, sizes with SKU and stock, pictures, description, categories, rating and the first reviews.

### How do I automatically get deporvillage.de product on deporvillage.de?

Ask an AI agent connected to Reduck to run reduck/deporvillage.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/get-product

### Is there a deporvillage.de API to get deporvillage.de product?

You do not need one. "Get deporvillage.de product" drives the real deporvillage.de pages in a browser, so it works whether or not deporvillage.de offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, tags, brand, flags, price, sizes, stock, title, images, rating, reviews, currency, categories, list_price, product_id, returnable, description, rating_count, review_count, reviews_scope, expert_opinion, loyalty_points.

### Do I need to be logged in to deporvillage.de?

No. It only uses pages of deporvillage.de that are reachable without signing in.

### Does it change anything on deporvillage.de, or only read data?

It only reads. It looks things up on deporvillage.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deporvillage.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deporvillage.de/get-product
