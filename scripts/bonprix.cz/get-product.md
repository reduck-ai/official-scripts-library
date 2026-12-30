# Get bonprix.cz product

Automatically get bonprix.cz product on bonprix.cz. Read one product page of the Czech bonprix shop (bonprix.cz) from its URL: name, price in Czech crowns, the struck-through price and discount when it is reduced, the earlier price, as coupon the discount code the shop's top bar offers with its condition (or null), the colour of the page and the other colours with their links, each size with its price and the availability label the size list gives, the pictures of the gallery, the average rating and review count, the reviews the page shows (rating, date, text in Czech, first name, size and colour bought, country), the description, the item number and the breadcrumbs. A link to a colour the product no longer has opens the product's default colour: the result then has that page's URL. A link to a product that does not exist is refused. The page shows no delivery line or delivery price (delivery is free above an order value), so those fields are null, and it takes no postcode or country.

- Site: bonprix.cz
- Address: `reduck/bonprix.cz/get-product`
- Updated: 2026-12-29 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonprix.cz/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonprix.cz/get-product
```

## Input

- `url` (string, required): The product page URL, as Search bonprix.cz products returns it (https://www.bonprix.cz/<name>/p-<style>/<catalogue number>/).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows before a size is chosen: the lowest price of the colour's sizes.
- `coupon` (string | null, required): The code offer the shop shows on the page for every order, in its words with its condition (for example a first-order discount code and a minimum order value). Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required): Null until a size is chosen: the page gives availability per size (see sizes).
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `new` (boolean, optional)
- `sale` (boolean, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `premium` (boolean, optional)
- `reviews` (array, optional)
- `style_id` (string, optional)
- `list_price` (number | null, optional): The struck-through price, which the page also gives as its best price of the last 30 days. Null when not reduced.
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `earlier_price` (number | null, optional): The price the page gives as "Dřívější cena".
- `catalog_number` (string | null, optional)
- `discount_percent` (number | null, optional)

## FAQ

### What does "Get bonprix.cz product" do?

Read one product page of the Czech bonprix shop (bonprix.cz) from its URL: name, price in Czech crowns, the struck-through price and discount when it is reduced, the earlier price, as coupon the discount code the shop's top bar offers with its condition (or null), the colour of the page and the other colours with their links, each size with its price and the availability label the size list gives, the pictures of the gallery, the average rating and review count, the reviews the page shows (rating, date, text in Czech, first name, size and colour bought, country), the description, the item number and the breadcrumbs. A link to a colour the product no longer has opens the product's default colour: the result then has that page's URL. A link to a product that does not exist is refused. The page shows no delivery line or delivery price (delivery is free above an order value), so those fields are null, and it takes no postcode or country.

### How do I automatically get bonprix.cz product on bonprix.cz?

Ask an AI agent connected to Reduck to run reduck/bonprix.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.cz/get-product

### Is there a bonprix.cz API to get bonprix.cz product?

You do not need one. "Get bonprix.cz product" drives the real bonprix.cz pages in a browser, so it works whether or not bonprix.cz offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, new, url, name, sale, brand, color, price, sizes, colors, coupon, images, rating, premium, reviews, currency, delivery, ships_to, style_id, condition, list_price, breadcrumbs, description, availability, review_count, earlier_price, catalog_number, shipping_price, discount_percent.

### Do I need to be logged in to bonprix.cz?

No. It only uses pages of bonprix.cz that are reachable without signing in.

### Does it change anything on bonprix.cz, or only read data?

It only reads. It looks things up on bonprix.cz and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonprix.cz/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.cz/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonprix.cz/get-product
