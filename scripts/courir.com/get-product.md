# Get a Courir France product

Automatically get a Courir France product on courir.com. Read one product of Courir France (courir.com) from its link or its product id: name, brand, description, category, price in euros and the price before the discount when the page shows one, the discount badge, whether the price is a "from" price, availability, colour and the other colours of the model (each a product of its own), sizes with their availability, labels, composition, pictures, average rating, review count and the reviews the page shows (the first 8, newest first: author, stars, title, text, dates). Texts are in French.

- Site: courir.com
- Address: `reduck/courir.com/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/courir.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/courir.com/get-product
```

## Input

- `url` (string, optional): A product page of courir.com, for example https://www.courir.com/fr/p/nike-air-force-1-low-1227773.html (the url of a search or deals item). Give url or product_id.
- `product_id` (string, optional): Courir product number, for example 1227773 (product_id of a search or deals item). Give url or product_id.

## Output

- `url` (string, required): The product page.
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required): Price in euros, VAT included; the lowest price of the sizes when price_from is true.
- `sizes` (array, required): The sizes of the product, in the page's order.
- `colors` (array, required): The colours of the model, each a product of its own.
- `coupon` (string | null, required): The myCOURIR member offer the page shows beside the price, in its words (for example Rejoignez myCOURIR : jusqu'à -40% sur vos achats.); null when it shows none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5; null when nobody rated the product.
- `reviews` (array | null, required): The reviews the page shows (the first 8, newest first); empty when there is none; null when the page did not draw its reviews this run.
- `currency` (string | null, required): EUR.
- `delivery` (string | null, required): Null: the page shows no home delivery line, only free delivery to a store.
- `ships_to` (string | null, required): Null: the page names no place; delivery is for France.
- `condition` (string | null, required): Null: the page shows no condition.
- `list_price` (number | null, required): The struck-through price; null when the page shows none.
- `product_id` (string, required): Courir product number.
- `availability` (string | null, required): InStock or OutOfStock, as the page declares it for the product.
- `review_count` (integer, required)
- `shipping_price` (number | null, required): Null: the page shows no home delivery price.
- `color` (string | null, optional): The colour of this product, as the page writes it.
- `labels` (array, optional): The badges on the pictures, for example Christmas Fever or Outlet.
- `category` (string | null, optional): The category path, for example Homme / CHAUSSURES / SNEAKERS.
- `price_from` (boolean, optional): True when the page shows the price as a starting price (sizes at different prices).
- `composition` (string | null, optional): The materials, as the page writes them.
- `description` (string | null, optional): The product description, in French.
- `discount_label` (string | null, optional): The discount badge as the page writes it, for example -21%.

## FAQ

### What does "Get a Courir France product" do?

Read one product of Courir France (courir.com) from its link or its product id: name, brand, description, category, price in euros and the price before the discount when the page shows one, the discount badge, whether the price is a "from" price, availability, colour and the other colours of the model (each a product of its own), sizes with their availability, labels, composition, pictures, average rating, review count and the reviews the page shows (the first 8, newest first: author, stars, title, text, dates). Texts are in French.

### How do I automatically get a Courir France product on courir.com?

Ask an AI agent connected to Reduck to run reduck/courir.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/courir.com/get-product

### Is there a courir.com API to get a Courir France product?

You do not need one. "Get a Courir France product" drives the real courir.com pages in a browser, so it works whether or not courir.com offers an API for this.

### What information do I need to provide?

Optional: url, product_id.

### What does it return?

It returns url, name, brand, color, price, sizes, colors, coupon, images, labels, rating, reviews, category, currency, delivery, ships_to, condition, list_price, price_from, product_id, composition, description, availability, review_count, discount_label, shipping_price.

### Do I need to be logged in to courir.com?

No. It only uses pages of courir.com that are reachable without signing in.

### Does it change anything on courir.com, or only read data?

It only reads. It looks things up on courir.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/courir.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/courir.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/courir.com/get-product
