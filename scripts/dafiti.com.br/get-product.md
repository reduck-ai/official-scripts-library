# Get Dafiti product

Automatically get Dafiti product on dafiti.com.br. Read one product of dafiti.com.br (Dafiti Brazil) from its link or its sku, as Search Dafiti products returns them. Returns its name, brand, sku, price in reais (price_note says "no Pix" when it is the price for that payment), the struck-through price and the discount when reduced, installments, seller and who delivers, color, the other colors of the model with their links, sizes with their stock, pictures, category, description, specifications, average rating, review count, the count for each number of stars, and the latest reviews that its page shows (4; Get Dafiti product reviews gives them all). coupon is the store-wide offer that the page shows (a discount on a first purchase for signing up by email): it covers selected products only, and the page does not say which. The page asks to choose a size before it says anything about stock, so availability is null for a product with several sizes, some of them in stock: see sizes. It is the page's low stock line for a product of a single size, and "Produto indisponível" when no size is left. The page quotes no delivery: the site does it only at the checkout of a signed-in shopper, so delivery, shipping_price and ships_to are null. A product that no longer exists fails with cause "not_found".

- Site: dafiti.com.br
- Address: `reduck/dafiti.com.br/get-product`
- Updated: 2026-12-28 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dafiti.com.br/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/get-product
```

## Input

- `sku` (string, optional): The sku of the product, as search-products returns it, for example NI288SHM88BFR. Give url or sku.
- `url` (string, optional): The link of the product page, for example https://www.dafiti.com.br/Tenis-Nike-Air-Max-Excee-Masculino-14290111.html. Give url or sku.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): The offer the page shows for a discount code, in its words, with its condition: the same on every product page, and the page does not say which products it covers. price never includes it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The struck-through price, null when none.
- `availability` (string | null, required): "Produto indisponível" when no size is left, or the low stock line of a product of a single size. Null when the page shows no stock line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `model` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional): The products of the same model in each color, this one included. Empty when it has only one.
- `seller` (string | null, optional)
- `reviews` (array | null, optional): The latest reviews, as the page shows them first. Empty when it has none, null when the site's reviews did not answer.
- `category` (array, optional)
- `discount` (string | null, optional)
- `in_stock` (boolean, optional): True when at least one size is in stock.
- `price_note` (string | null, optional): "no Pix" when the price is the one for a Pix payment. installments then gives the total by card.
- `description` (string | null, optional)
- `delivered_by` (string | null, optional)
- `installments` (string | null, optional): The payments by card, for example "R$ 172,20 em 4x sem juros no cartão".
- `specifications` (array, optional)
- `rating_breakdown` (object | null, optional): The number of reviews for each number of stars. Null when nobody rated it.
- `short_description` (string | null, optional)

## FAQ

### What does "Get Dafiti product" do?

Read one product of dafiti.com.br (Dafiti Brazil) from its link or its sku, as Search Dafiti products returns them. Returns its name, brand, sku, price in reais (price_note says "no Pix" when it is the price for that payment), the struck-through price and the discount when reduced, installments, seller and who delivers, color, the other colors of the model with their links, sizes with their stock, pictures, category, description, specifications, average rating, review count, the count for each number of stars, and the latest reviews that its page shows (4; Get Dafiti product reviews gives them all). coupon is the store-wide offer that the page shows (a discount on a first purchase for signing up by email): it covers selected products only, and the page does not say which. The page asks to choose a size before it says anything about stock, so availability is null for a product with several sizes, some of them in stock: see sizes. It is the page's low stock line for a product of a single size, and "Produto indisponível" when no size is left. The page quotes no delivery: the site does it only at the checkout of a signed-in shopper, so delivery, shipping_price and ships_to are null. A product that no longer exists fails with cause "not_found".

### How do I automatically get Dafiti product on dafiti.com.br?

Ask an AI agent connected to Reduck to run reduck/dafiti.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/get-product

### Is there a dafiti.com.br API to get Dafiti product?

You do not need one. "Get Dafiti product" drives the real dafiti.com.br pages in a browser, so it works whether or not dafiti.com.br offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, name, brand, color, model, price, sizes, colors, coupon, images, rating, seller, reviews, category, currency, delivery, discount, in_stock, ships_to, condition, list_price, price_note, description, availability, delivered_by, installments, review_count, shipping_price, specifications, rating_breakdown, short_description.

### Do I need to be logged in to dafiti.com.br?

No. It only uses pages of dafiti.com.br that are reachable without signing in.

### Does it change anything on dafiti.com.br, or only read data?

It only reads. It looks things up on dafiti.com.br and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dafiti.com.br/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dafiti.com.br/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dafiti.com.br/get-product
