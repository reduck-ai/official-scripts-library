# Get bonprix.fr product

Automatically get bonprix.fr product on bonprix.fr. Read one product of bonprix France (bonprix.fr: fashion, lingerie, shoes, home) in one colour, from its link or its id, as Search bonprix.fr products and List bonprix.fr deals return them. Returns name, brand, colour, price in euros, the struck-through price, the best price of the last 30 days and the previous price when the page gives them, discount, coupon, pictures, stock line, delivery options with their prices, rating, review count and the latest reviews the page shows, description, material and other details, category path, every colour (and cup or fastening) with its own id and link, and every size with its price, stock line and delivery time. price is that of the cheapest size, and price_from says when the sizes differ. availability is the line of the first size in stock, or that the colour is sold out; sizes gives each one. shipping_price is that of home delivery; delivery_options also gives the pickup point, free above an order value. coupon is what the shop offers on any order to pay less than price, with its condition, such as the code in its top bar or a newsletter sign-up. A link to a colour that the shop no longer has opens another colour of the same product: the result has that page's url and id. A product that the shop no longer has fails with cause not_found. The shop has no setting for a delivery place, so ships_to is null. Texts are in French.

- Site: bonprix.fr
- Address: `reduck/bonprix.fr/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bonprix.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bonprix.fr/get-product
```

## Input

- `id` (string, optional): Style number and article number of one colour, such as 706325724/948966. Give url or id.
- `url` (string, optional): The product's link, such as https://www.bonprix.fr/pull-col-roule-en-fine-maille/p-706325724/948966/. Give url or id.

## Output

- `id` (string, required): Style number and article number of the colour, as style/article.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `colors` (array, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price and what it saves, with its condition, in the shop's words. Several are separated by " | ", and they do not add up. price never includes it. Null when the shop shows none.
- `images` (array, required)
- `rating` (number | null, required): Out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line of the page.
- `ships_to` (string | null, required): Null: the page names no place.
- `condition` (string | null, required): Null: the page states none.
- `list_price` (number | null, required): The price struck through beside price. Null when the page strikes none, also when it gives best_price_30_days instead.
- `availability` (string | null, required): The line of the first size in stock, else that the colour is sold out.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price of home delivery, per order.
- `new` (boolean, optional)
- `sale` (boolean, optional): True when the page has the shop's "Bons plans" badge.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `pieces` (integer | null, optional): The number of pieces in a set.
- `premium` (boolean, optional)
- `reviews` (array, optional): The latest reviews that the page shows.
- `variant` (string | null, optional): The cup of a bra or the fastening of a curtain.
- `in_stock` (boolean, optional): True when one size at least is in stock.
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `price_from` (boolean, optional): True when the page writes that prices start at price: it is that of the cheapest size.
- `description` (string | null, optional)
- `piece_price` (number | null, optional)
- `delivery_time` (string | null, optional): The delivery time of the size that availability is of.
- `previous_price` (number | null, optional): The "Prix précédent", when the page gives it.
- `delivery_options` (array, optional): Each way to deliver with its price, in the page's words.
- `discount_percent` (number | null, optional)
- `best_price_30_days` (number | null, optional): The "Meilleur prix 30 jours", when the page gives it: the discount counts from it.

## FAQ

### What does "Get bonprix.fr product" do?

Read one product of bonprix France (bonprix.fr: fashion, lingerie, shoes, home) in one colour, from its link or its id, as Search bonprix.fr products and List bonprix.fr deals return them. Returns name, brand, colour, price in euros, the struck-through price, the best price of the last 30 days and the previous price when the page gives them, discount, coupon, pictures, stock line, delivery options with their prices, rating, review count and the latest reviews the page shows, description, material and other details, category path, every colour (and cup or fastening) with its own id and link, and every size with its price, stock line and delivery time. price is that of the cheapest size, and price_from says when the sizes differ. availability is the line of the first size in stock, or that the colour is sold out; sizes gives each one. shipping_price is that of home delivery; delivery_options also gives the pickup point, free above an order value. coupon is what the shop offers on any order to pay less than price, with its condition, such as the code in its top bar or a newsletter sign-up. A link to a colour that the shop no longer has opens another colour of the same product: the result has that page's url and id. A product that the shop no longer has fails with cause not_found. The shop has no setting for a delivery place, so ships_to is null. Texts are in French.

### How do I automatically get bonprix.fr product on bonprix.fr?

Ask an AI agent connected to Reduck to run reduck/bonprix.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.fr/get-product

### Is there a bonprix.fr API to get bonprix.fr product?

You do not need one. "Get bonprix.fr product" drives the real bonprix.fr pages in a browser, so it works whether or not bonprix.fr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, new, url, name, sale, brand, color, price, sizes, colors, coupon, images, pieces, rating, premium, reviews, variant, currency, delivery, in_stock, ships_to, condition, attributes, breadcrumb, list_price, price_from, description, piece_price, availability, review_count, delivery_time, previous_price, shipping_price, delivery_options, discount_percent, best_price_30_days.

### Do I need to be logged in to bonprix.fr?

No. It only uses pages of bonprix.fr that are reachable without signing in.

### Does it change anything on bonprix.fr, or only read data?

It only reads. It looks things up on bonprix.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bonprix.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bonprix.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bonprix.fr/get-product
