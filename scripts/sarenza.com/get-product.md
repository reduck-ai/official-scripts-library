# Get a Sarenza product

Automatically get a Sarenza product on sarenza.com. Read one product of Sarenza France (www.sarenza.com, EUR) from its link or its id (PCID_...). It returns name, brand, model, colour, price, price before the discount, the discount label, the lowest price of the last 30 days, stock, breadcrumb, the product details (materials, heel height, closing, size advice...), the pictures, the other colours of the model, and each size with its price, stock and sellers (Sarenza or partner shops). It also returns the reviews the page holds: average rating, review count, recommendation percent, ratings by topic, the review summary of the site, and each review with its date, author, rating, text and ratings by topic. An unknown product gives an error.

- Site: sarenza.com
- Address: `reduck/sarenza.com/get-product`
- Updated: 2026-12-14 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/sarenza.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/sarenza.com/get-product
```

## Input

- `url` (string, optional): A product page of Sarenza France, for example https://www.sarenza.com/fr/fr/baskets-basses-u530k-blanc/PCID_1011656002.html. Give url or product_id.
- `product_id` (string, optional): The product id of one colour, as search-products and list_deals give it, for example PCID_1011656002. Give url or product_id.

## Output

- `url` (string, required)
- `sizes` (array, required): The sizes of this colour.
- `reviews` (array, required)
- `product_id` (string, required): The id of this colour, for example PCID_1011656002.
- `name` (string | null, optional)
- `badge` (string | null, optional): The site's code of the badge, for example OP_SRZ.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `model` (string | null, optional)
- `price` (number | null, optional): In EUR.
- `stock` (integer | null, optional)
- `colors` (array, optional): Every colour of the model, each a product of its own.
- `images` (array, optional)
- `is_new` (boolean, optional)
- `rating` (number | null, optional): Out of 5.
- `sellers` (array, optional): Sarenza, or the partner shops of its marketplace.
- `currency` (string | null, optional)
- `in_stock` (boolean, optional): True when at least one size can be ordered.
- `master_id` (string | null, optional): The id shared by every colour of the model.
- `attributes` (array, optional): The product details the page shows: heel height, closing, materials, size advice...
- `categories` (array, optional): The breadcrumb, for example Femme, Chaussures, Baskets, Baskets basses.
- `list_price` (number | null, optional): The struck-through price. Null when the product has no discount.
- `price_from` (boolean, optional): True when the sizes or sellers have different prices and price is the lowest.
- `sub_ratings` (array, optional)
- `review_count` (integer, optional)
- `discount_label` (string | null, optional): For example -40%.
- `review_summary` (string | null, optional): The summary of the reviews the site shows, in French.
- `supplier_color` (string | null, optional): The colour name the brand gives, for example WHITE.
- `publication_date` (string | null, optional)
- `lowest_price_30_days` (number | null, optional)
- `recommendation_percent` (number | null, optional)
- `discount_vs_lowest_30_days` (string | null, optional)

## FAQ

### What does "Get a Sarenza product" do?

Read one product of Sarenza France (www.sarenza.com, EUR) from its link or its id (PCID_...). It returns name, brand, model, colour, price, price before the discount, the discount label, the lowest price of the last 30 days, stock, breadcrumb, the product details (materials, heel height, closing, size advice...), the pictures, the other colours of the model, and each size with its price, stock and sellers (Sarenza or partner shops). It also returns the reviews the page holds: average rating, review count, recommendation percent, ratings by topic, the review summary of the site, and each review with its date, author, rating, text and ratings by topic. An unknown product gives an error.

### How do I automatically get a Sarenza product on sarenza.com?

Ask an AI agent connected to Reduck to run reduck/sarenza.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sarenza.com/get-product

### Is there a sarenza.com API to get a Sarenza product?

You do not need one. "Get a Sarenza product" drives the real sarenza.com pages in a browser, so it works whether or not sarenza.com offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns url, name, badge, brand, color, model, price, sizes, stock, colors, images, is_new, rating, reviews, sellers, currency, in_stock, master_id, attributes, categories, list_price, price_from, product_id, sub_ratings, review_count, discount_label, review_summary, supplier_color, publication_date, lowest_price_30_days, recommendation_percent, discount_vs_lowest_30_days.

### Do I need to be logged in to sarenza.com?

No. It only uses pages of sarenza.com that are reachable without signing in.

### Does it change anything on sarenza.com, or only read data?

It only reads. It looks things up on sarenza.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/sarenza.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/sarenza.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/sarenza.com/get-product
