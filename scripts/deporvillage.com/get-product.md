# Get deporvillage.com product

Automatically get deporvillage.com product on deporvillage.com. Get one deporvillage.com (Spain) product by its URL or its SKU: name, brand, price and recommended price, the lowest price of the last 30 days when the page shows it, pictures, rating and review count, stock of each size, stock and delivery line, delivery costs, description, expert opinion, categories, loyalty points and the first reviews. An optional country sets where to deliver, as the site's country picker does (the site takes no postcode): prices then show in that country's currency, and ships_to names the place the page shows. For a product with several sizes, the page shows its stock and delivery line only once a size is chosen, so availability and delivery are null and sizes gives the stock of each. The site gives a delivery price only under a minimum basket, so shipping_price is null and shipping_costs holds its text. The page shows no coupon, so coupon is null. A URL that is no product fails with an error that says so.

- Site: deporvillage.com
- Address: `reduck/deporvillage.com/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/deporvillage.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/get-product
```

## Input

- `sku` (string, optional): The SKU of a model, e.g. "AS2-1013A177-750-U", as search-products returns it. The script finds it with the site's search. Give url or sku.
- `url` (string, optional): The product page, e.g. https://www.deporvillage.com/zapatillas-asics-superblast-3-amarillo-fosforito-azul-agua, as search-products returns it. Give url or sku.
- `country` (string, optional): The country to deliver to, as a code ("FR", "PT", "CH"), set as the site's "Enviar a" picker does: prices then show in that country's currency. Without it, the site picks the country from the address of the browser. A country the picker does not list fails with an error that says so.

## Output

- `url` (string, required)
- `name` (string, required)
- `sku` (string, optional)
- `brand` (string | null, optional)
- `flags` (array, optional): new, clearance, exclusive.
- `price` (number | null, optional): The sale price.
- `sizes` (array, optional): One entry for a product with no size, with an empty name.
- `stock` (string | null, optional): The stock level of the model as the site codes it, e.g. "FULL_STOCK", "ONE_STOCK", "NO_STOCK".
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words. The product page shows no coupon: null.
- `images` (array, optional)
- `rating` (number | null, optional): The average rating, out of 5. Null when nobody rated the product.
- `reviews` (array, optional): The reviews the page shows.
- `currency` (string | null, optional): ISO 4217 code.
- `delivery` (string | null, optional): The delivery line, in the page's words, e.g. "Producto en Stock. Entrega en 24h". Null for a product with sizes: the page shows it only once a size is chosen.
- `ships_to` (string | null, optional): The place the page delivers to, as its header names it, e.g. "Enviar a España".
- `condition` (string | null, optional): The site sells new products and shows no condition: null.
- `price_tag` (string | null, optional): The tag over the price, in the page's words, e.g. "Precio mínimo del mes". Null when there is none.
- `categories` (array, optional): The breadcrumb of the product, from the top.
- `list_price` (number | null, optional): The recommended price ("Precio recomendado") the page shows crossed out, when the price is below it.
- `product_id` (string, optional)
- `returnable` (boolean, optional)
- `description` (string | null, optional): The product text as the site holds it: HTML for most products.
- `availability` (string | null, optional): The stock and delivery line, in the page's words, e.g. "Última unidad en stock | Producto en Stock. Entrega en 24h". Null for a product with sizes: the page shows it only once a size is chosen, and `sizes` gives the stock code of each.
- `review_count` (number | null, optional): The count of opinions shown beside the stars ("6 Opiniones"). Null when nobody rated the product.
- `expert_opinion` (string | null, optional)
- `loyalty_points` (number | null, optional): The deporXperience points the purchase earns.
- `shipping_costs` (string | null, optional): What the page says of delivery costs, in its words, with the minimum basket for free delivery. The text can be about Spain when another country is set.
- `shipping_price` (number | null, optional): The page gives the delivery price only under a minimum basket, in `shipping_costs`: null.
- `reference_price` (number | null, optional): The earlier price the page compares the price with, such as the lowest of the last 30 days. Null when the page shows none.
- `other_colors_reviews` (number | null, optional): The opinions of the other colors of the model, which the page counts apart.
- `reference_price_text` (string | null, optional): The line of the reference price, in the page's words, e.g. "Precio más bajo de los últimos 30 días: 100,95 €".

## FAQ

### What does "Get deporvillage.com product" do?

Get one deporvillage.com (Spain) product by its URL or its SKU: name, brand, price and recommended price, the lowest price of the last 30 days when the page shows it, pictures, rating and review count, stock of each size, stock and delivery line, delivery costs, description, expert opinion, categories, loyalty points and the first reviews. An optional country sets where to deliver, as the site's country picker does (the site takes no postcode): prices then show in that country's currency, and ships_to names the place the page shows. For a product with several sizes, the page shows its stock and delivery line only once a size is chosen, so availability and delivery are null and sizes gives the stock of each. The site gives a delivery price only under a minimum basket, so shipping_price is null and shipping_costs holds its text. The page shows no coupon, so coupon is null. A URL that is no product fails with an error that says so.

### How do I automatically get deporvillage.com product on deporvillage.com?

Ask an AI agent connected to Reduck to run reduck/deporvillage.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/get-product

### Is there a deporvillage.com API to get deporvillage.com product?

You do not need one. "Get deporvillage.com product" drives the real deporvillage.com pages in a browser, so it works whether or not deporvillage.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, country.

### What does it return?

It returns sku, url, name, brand, flags, price, sizes, stock, coupon, images, rating, reviews, currency, delivery, ships_to, condition, price_tag, categories, list_price, product_id, returnable, description, availability, review_count, expert_opinion, loyalty_points, shipping_costs, shipping_price, reference_price, other_colors_reviews, reference_price_text.

### Do I need to be logged in to deporvillage.com?

No. It only uses pages of deporvillage.com that are reachable without signing in.

### Does it change anything on deporvillage.com, or only read data?

It only reads. It looks things up on deporvillage.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/deporvillage.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/deporvillage.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/deporvillage.com/get-product
