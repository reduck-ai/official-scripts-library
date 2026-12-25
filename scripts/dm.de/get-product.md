# Get dm product

Automatically get dm product on dm.de. Get a dm Germany product with its price in euros, unit price, ingredients, availability and rating.

- Site: dm.de
- Address: `reduck/dm.de/get-product`
- Updated: 2026-12-24 (v5)
- Author: Reduck AI (reduck)

## About

Use it to check a product on dm.de from its id or link. You also get the barcode, the other sizes or colors and the description sections, in German. Prices and availability are those for a guest with no store chosen; stock in one dm store is not included. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dm.de/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dm.de/get-product
```

## Input

- `product` (string, required): dm product id (the product_id of Search dm products, the number after /p/d/ in a product link), or the product link itself.

## Output

- `url` (string | null, required)
- `name` (string | null, required)
- `price` (number | null, required): Price, VAT included.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated the product.
- `currency` (string | null, required): Currency of the price, EUR.
- `delivery` (string | null, required): The home delivery line dm shows under the stock line, in German, for example "Standardversand 2-3 Werktage". Null when it shows none.
- `ships_to` (string | null, required): Null: dm names no delivery place. It delivers in Germany on the same terms everywhere.
- `condition` (string | null, required): Null: dm shows no condition.
- `requested` (string, required): The product argument as given.
- `product_id` (string, required): dm product id (dm article number).
- `availability` (string | null, required): The stock line dm shows, in German, for example "Lieferbar" or "Momentan nicht lieferbar".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What dm asks to deliver one order in Germany, in euros, for a shopper with no dm account. An account gets free delivery from an order value dm sets. Null when dm does not deliver the product now.
- `gtin` (string | null, optional): EAN (GTIN) barcode.
- `brand` (string | null, optional)
- `labels` (array, optional): Short labels dm shows on the product, for example Vegan.
- `sections` (array, optional): The description sections of the page, each with its heading and its text.
- `variants` (array, optional): The other sizes or colors of the product, each its own product id, this one included. Empty when there are none.
- `breadcrumb` (array, optional): Category path, in German.
- `list_price` (number | null, optional): The price before the discount, struck through on the page. Null when the product is not reduced.
- `price_note` (string | null, optional): The note dm shows next to the price, for example since when the price did not go up. Null when none is shown.
- `is_pharmacy` (boolean | null, optional)
- `purchasable` (boolean | null, optional): True when the online shop sells the product now.
- `unit_price_text` (string | null, optional): Contents and price per unit as dm shows it.
- `quantity_options` (array, optional): The quantities the shop lets a person pick.
- `availability_lines` (array, optional): Every availability line dm shows, home delivery first, then the dm stores.

## FAQ

### What does "Get dm product" do?

Fetch one dm Germany (dm.de, the German store) product page by product id or product link. Returns name, brand, barcode number, link, price in euros, price before a discount, unit price text, the price note dm shows (for example since when the price did not go up), category path, images, labels, the description sections (description, features, ingredients, use and others), the stock line, the home delivery line, the delivery price of one order for a shopper with no dm account, the quantities the shop lets a person order, the other sizes or colors with their product ids, rating and review count. Prices and availability are what dm shows a new guest with no dm store chosen; availability in one dm store is not part of it. Texts are in German. An unknown product id fails with an error that says so.

### How do I automatically get dm product on dm.de?

Ask an AI agent connected to Reduck to run reduck/dm.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dm.de/get-product

### Is there a dm.de API to get dm product?

You do not need one. "Get dm product" drives the real dm.de pages in a browser, so it works whether or not dm.de offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns url, gtin, name, brand, price, images, labels, rating, currency, delivery, sections, ships_to, variants, condition, requested, breadcrumb, list_price, price_note, product_id, is_pharmacy, purchasable, availability, review_count, shipping_price, unit_price_text, quantity_options, availability_lines.

### Do I need to be logged in to dm.de?

No. It only uses pages of dm.de that are reachable without signing in.

### Does it change anything on dm.de, or only read data?

It only reads. It looks things up on dm.de and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dm.de/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dm.de/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dm.de/get-product
