# Get Cleor product

Automatically get Cleor product on cleor.com. Read one product of Cleor (cleor.com, France) from its URL or its id (the number after P in the URL, e.g. 253205): name, reference, brand, price, price before a discount, badges (such as "Ventes Privées", a members' sale whose price is shown only to signed-in members), options (sizes) with their values, stock and delivery lines as the page writes them, pictures of the gallery, rating when the page has one, description and characteristics. An id or URL of a product that no longer exists fails with an error that says so. Cleor delivers from France with one promise for the whole country, so the product takes no place.

- Site: cleor.com
- Address: `reduck/cleor.com/get-product`
- Updated: 2027-01-01 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cleor.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cleor.com/get-product
```

## Input

- `id` (string, optional): Cleor's product id (253205 or P253205), when the URL is not known.
- `url` (string, optional): The product page, as search-products returns it (https://www.cleor.com/...-P253205.htm).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `badges` (array, optional)
- `coupon` (string | null, optional): Null: the product page shows no code or box to tick.
- `images` (array, optional)
- `rating` (number | null, optional)
- `options` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery line of the page, in its words ("LIVRAISON GRATUITE").
- `ships_to` (string | null, optional): Null: the page names no place.
- `condition` (string | null, optional)
- `reference` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price beside price. Null when the page strikes none.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, in its words (it can say that the stock depends on the chosen size).
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): 0 when the page marks delivery as free. Null when the page shows no delivery price.
- `characteristics` (array, optional)

## FAQ

### What does "Get Cleor product" do?

Read one product of Cleor (cleor.com, France) from its URL or its id (the number after P in the URL, e.g. 253205): name, reference, brand, price, price before a discount, badges (such as "Ventes Privées", a members' sale whose price is shown only to signed-in members), options (sizes) with their values, stock and delivery lines as the page writes them, pictures of the gallery, rating when the page has one, description and characteristics. An id or URL of a product that no longer exists fails with an error that says so. Cleor delivers from France with one promise for the whole country, so the product takes no place.

### How do I automatically get Cleor product on cleor.com?

Ask an AI agent connected to Reduck to run reduck/cleor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cleor.com/get-product

### Is there a cleor.com API to get Cleor product?

You do not need one. "Get Cleor product" drives the real cleor.com pages in a browser, so it works whether or not cleor.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, gtin, name, brand, price, badges, coupon, images, rating, options, currency, delivery, ships_to, condition, reference, list_price, price_text, description, availability, review_count, shipping_price, characteristics.

### Do I need to be logged in to cleor.com?

No. It only uses pages of cleor.com that are reachable without signing in.

### Does it change anything on cleor.com, or only read data?

It only reads. It looks things up on cleor.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cleor.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cleor.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cleor.com/get-product
