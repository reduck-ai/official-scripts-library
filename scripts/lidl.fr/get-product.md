# Get Lidl France product

Automatically get Lidl France product on lidl.fr. Read one product of the Lidl France online shop (lidl.fr) from its URL or its product number: name, brand, category, price in euros, price before discount (earlier, recommended or bundle price) and discount, pictures, stock line, delivery line and home delivery charge, rating and review count with the first reviews the page shows, its options (colour, size) with the product number of each, GTINs, description and badges. A product number that Lidl does not know fails with cause "not_found". When Lidl refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: lidl.fr
- Address: `reduck/lidl.fr/get-product`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/lidl.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/lidl.fr/get-product
```

## Input

- `id` (string, optional): Lidl's product number (the digits after /p in its URL), when the URL is not known.
- `url` (string, optional): The product's page on lidl.fr, as search-products returns it.

## Output

- `id` (string, required): Lidl's product number, which Get Lidl product takes.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, for example "Livraison au plus tard le lun. 21.12.2026". Null when the page shows none.
- `condition` (string | null, required): Null: Lidl's page states no condition for a new product.
- `availability` (string | null, required): The stock line of the page, for example "Disponible à la livraison".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Home delivery charge of the page's delivery rates, 0 when the page says delivery is free.
- `brand` (string | null, optional)
- `gtins` (array, optional)
- `badges` (array, optional): The ribbons and seals of the page, for example "Meilleurs avis des clients".
- `reviews` (array, optional): The reviews the page shows first (the six best rated).
- `category` (string | null, optional)
- `variants` (array, optional): The options the page offers (colour, size), with the product id of each value.
- `full_name` (string | null, optional): The name with its brand, as Lidl gives it.
- `list_price` (number | null, optional): The struck or reference price the page shows: the earlier price, the recommended price, or the price of the items bought separately for a bundle.
- `price_from` (boolean, optional): True when the page says the price is a starting price (its variants have different prices).
- `description` (string | null, optional): The product description, as text.
- `discount_text` (string | null, optional): Lidl's label for the discount, for example "Moins cher" on a bundle.
- `discount_percent` (number | null, optional): The percentage the page shows, when it shows one.
- `list_price_is_recommended` (boolean | null, optional): True when the price before discount is the manufacturer's recommended price.

## FAQ

### What does "Get Lidl France product" do?

Read one product of the Lidl France online shop (lidl.fr) from its URL or its product number: name, brand, category, price in euros, price before discount (earlier, recommended or bundle price) and discount, pictures, stock line, delivery line and home delivery charge, rating and review count with the first reviews the page shows, its options (colour, size) with the product number of each, GTINs, description and badges. A product number that Lidl does not know fails with cause "not_found". When Lidl refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Lidl France product on lidl.fr?

Ask an AI agent connected to Reduck to run reduck/lidl.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.fr/get-product

### Is there a lidl.fr API to get Lidl France product?

You do not need one. "Get Lidl France product" drives the real lidl.fr pages in a browser, so it works whether or not lidl.fr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, brand, gtins, price, badges, images, rating, reviews, category, currency, delivery, variants, condition, full_name, list_price, price_from, description, availability, review_count, discount_text, shipping_price, discount_percent, list_price_is_recommended.

### Do I need to be logged in to lidl.fr?

No. It only uses pages of lidl.fr that are reachable without signing in.

### Does it change anything on lidl.fr, or only read data?

It only reads. It looks things up on lidl.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/lidl.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/lidl.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/lidl.fr/get-product
