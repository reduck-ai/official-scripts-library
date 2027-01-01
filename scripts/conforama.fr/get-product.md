# Get Conforama product

Automatically get Conforama product on conforama.fr. Get the details of one Conforama product: price in euros, availability, seller, rating and main characteristics.

- Site: conforama.fr
- Address: `reduck/conforama.fr/get-product`
- Updated: 2026-12-28 (v8)
- Author: Reduck AI (reduck)

## About

Use it to check a product before you buy, or to compare products. You also get the eco-participation, the condition, the description, the images and the category path. A link that is not a Conforama product page fails with an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/conforama.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/conforama.fr/get-product
```

## Input

- `product` (string, required): Product id such as 769466 (marketplace ids look like M76822802), or the link of the Conforama product page, as returned by Search Conforama products.
- `zipCode` (string, optional): A postcode of France, such as 69003. Stock and delivery are then those of the Conforama store nearest to it, the first the site's store picker lists; ships_to names that store. Leave out for the site's national answer.

## Output

- `url` (string, required)
- `name` (string, required)
- `product_id` (string, required)
- `gtin` (string | null, optional): EAN barcode.
- `price` (number | null, optional): Current price in euros, without the coupon.
- `coupon` (string | null, optional): What the shopper must do to pay less than price, in the page's words, such as -10% à l'achat d'un matelas + sommier en 160x200 et +. Code LITERIE-10, or a refund offer. Several are separated by |. Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The first delivery line as the page writes it, with its delay and price, such as Livré sous 4 jours dès 69€, or Indisponible when the product is not delivered.
- `eco_part` (number | null, optional): Eco-participation in euros, already included in the price.
- `features` (array, optional)
- `ships_to` (string | null, optional): The Conforama store the page names, such as Caluire: stock and delivery are as the page shows them for that store. Null when no store is chosen.
- `condition` (string | null, optional): The condition a partner's offer shows, such as Neuf. Null when the page shows none.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): Struck-through price in euros when the product is discounted.
- `description` (string | null, optional)
- `availability` (string | null, optional): As the page writes it: the store pickup line (Retrait disponible) when pickup is open, else the first delivery line.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): What the first delivery option adds to the price, in euros; 0 when free. Null when the page gives only a starting price (dès 69€) or none.

## FAQ

### What does "Get Conforama product" do?

Fetch one Conforama.fr product page by its product id (for example 769466) or its page link, both returned by Search Conforama products. Returns name, EAN, price and struck-through list price in euros, the coupon (a promo code or a refund offer, in the page's words), eco-participation, availability and the first delivery line as the page writes them, the shipping price when the page gives a fixed one, the condition of a partner's offer, rating and review count, the seller, description, images, breadcrumb and the main characteristics. Pass zipCode, a French postcode, to read stock and delivery for the Conforama store nearest to it; ships_to names that store, and is null when none is chosen. A postcode the site does not know and a link that is not a Conforama product page each fail with an error that says so.

### How do I automatically get Conforama product on conforama.fr?

Ask an AI agent connected to Reduck to run reduck/conforama.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conforama.fr/get-product

### Is there a conforama.fr API to get Conforama product?

You do not need one. "Get Conforama product" drives the real conforama.fr pages in a browser, so it works whether or not conforama.fr offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, gtin, name, price, coupon, images, rating, seller, currency, delivery, eco_part, features, ships_to, condition, breadcrumb, list_price, product_id, description, availability, review_count, shipping_price.

### Do I need to be logged in to conforama.fr?

No. It only uses pages of conforama.fr that are reachable without signing in.

### Does it change anything on conforama.fr, or only read data?

It only reads. It looks things up on conforama.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/conforama.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/conforama.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/conforama.fr/get-product
