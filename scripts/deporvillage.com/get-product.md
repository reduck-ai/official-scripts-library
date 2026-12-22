# Get deporvillage.com product

Automatically get deporvillage.com product on deporvillage.com. Get one deporvillage.com (Spain) product by its URL or its SKU: name, brand, price and recommended price in EUR, pictures, rating and review count, stock of each size, description, expert opinion, categories, loyalty points and the first reviews. The product page shows no stock or delivery line before a size is chosen, so availability, delivery and shipping_price are null. A URL that is no product fails with an error that says so.

- Site: deporvillage.com
- Address: `reduck/deporvillage.com/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deporvillage.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/get-product
```

## Input

- `sku` (string, optional): The SKU of a model, e.g. "AS2-1013A177-750-U", as search-products returns it. The script finds it with the site's search. Give url or sku.
- `url` (string, optional): The product page, e.g. https://www.deporvillage.com/zapatillas-asics-superblast-3-amarillo-fosforito-azul-agua, as search-products returns it. Give url or sku.

## Output

- `url` (string, required)
- `name` (string, required)
- `sku` (string, optional)
- `brand` (string | null, optional)
- `flags` (array, optional): new, clearance, exclusive.
- `price` (number | null, optional): The sale price.
- `sizes` (array, optional): One entry for a product with no size, with an empty name.
- `stock` (string | null, optional): The stock level of the model as the site codes it, e.g. "FULL_STOCK", "ONE_STOCK", "NO_STOCK".
- `images` (array, optional)
- `rating` (number | null, optional): The average rating, out of 5. Null when nobody rated the product.
- `reviews` (array, optional): The reviews the page shows.
- `currency` (string | null, optional): ISO 4217 code.
- `delivery` (string | null, optional): The page shows no delivery line before a size is chosen: null.
- `condition` (string | null, optional): The site sells new products and shows no condition: null.
- `categories` (array, optional): The breadcrumb of the product, from the top.
- `list_price` (number | null, optional): The recommended price ("Precio recomendado") the page shows crossed out, when the price is below it.
- `product_id` (string, optional)
- `returnable` (boolean, optional)
- `description` (string | null, optional): The product text as the site holds it: HTML for most products.
- `availability` (string | null, optional): The page shows no stock or delivery line before a size is chosen: null. `stock` and `sizes` give the site's stock codes.
- `review_count` (number | null, optional): The count of opinions shown beside the stars ("6 Opiniones"). Null when nobody rated the product.
- `expert_opinion` (string | null, optional)
- `loyalty_points` (number | null, optional): The deporXperience points the purchase earns.
- `shipping_price` (number | null, optional): The page shows no delivery price: null.
- `other_colors_reviews` (number | null, optional): The opinions of the other colors of the model, which the page counts apart.

## FAQ

### What does "Get deporvillage.com product" do?

Get one deporvillage.com (Spain) product by its URL or its SKU: name, brand, price and recommended price in EUR, pictures, rating and review count, stock of each size, description, expert opinion, categories, loyalty points and the first reviews. The product page shows no stock or delivery line before a size is chosen, so availability, delivery and shipping_price are null. A URL that is no product fails with an error that says so.

### How do I automatically get deporvillage.com product on deporvillage.com?

Ask an AI agent connected to Reduck to run reduck/deporvillage.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/get-product

### Is there a deporvillage.com API to get deporvillage.com product?

You do not need one. "Get deporvillage.com product" drives the real deporvillage.com pages in a browser, so it works whether or not deporvillage.com offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, name, brand, flags, price, sizes, stock, images, rating, reviews, currency, delivery, condition, categories, list_price, product_id, returnable, description, availability, review_count, expert_opinion, loyalty_points, shipping_price, other_colors_reviews.

### Do I need to be logged in to deporvillage.com?

No. It only uses pages of deporvillage.com that are reachable without signing in.

### Does it change anything on deporvillage.com, or only read data?

It only reads. It looks things up on deporvillage.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deporvillage.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deporvillage.com/get-product
