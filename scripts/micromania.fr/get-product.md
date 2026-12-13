# Get Micromania product

Automatically get Micromania product on micromania.fr. Get the details of one Micromania product: price, availability, condition, release date and description.

- Site: micromania.fr
- Address: `reduck/micromania.fr/get-product`
- Updated: 2026-12-12 (v6)
- Author: Reduck AI (reduck)

## About

Use it to check a product on micromania.fr from the link that Search Micromania products gives. You get the title, brand, barcode number, price and struck-through price in euros, rating, seller, images and whether you can add it to the cart. A link that is not a product page fails with an error. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/micromania.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/micromania.fr/get-product
```

## Input

- `url` (string, required): Link of a Micromania product page, as Search Micromania products returns it in url, such as https://www.micromania.fr/p/booster-pokemon-mega-brave-ou-mega-symphonia-japonais-152771.html.

## Output

- `sku` (string, required): Micromania product id.
- `url` (string | null, required)
- `name` (string | null, required)
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): Price in euros of the state (new or second-hand) that the page is open on. Never a trade-in, member or monthly price.
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The first delivery option of the page, in French, with its date, condition and cost, for example Livraison Point Relais Chronopost estimée le : mercredi 16 déc. Offerte dés 59,99€ d’achat (hors console et livre) - 3,99 €. It ends with the site's words when delivery is free for this product, for example Offert !. Null when the page shows none, as for a product sold in stores only.
- `condition` (string | null, optional): The state the page shows, in French, for example Occasion (second-hand). Null when the page's data says the product is new. A pack of new products can have Neuf (new): its data does not say it is new.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): Struck-through price in euros, when the site shows one.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, in French, for example De retour en stock le : lundi 28 déc. or Bannière victime de son succès (sold out); else its first delivery line, else its store line.
- `release_date` (string | null, optional): Release date as the page states it.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): Price in euros of the option in delivery, for this product alone. Null when the page gives no amount, also when it says in words that delivery is free: read the end of delivery then.
- `can_add_to_cart` (boolean, optional)

## FAQ

### What does "Get Micromania product" do?

Fetch one Micromania.fr product page from its link (the url that Search Micromania products returns). Returns sku, name, brand, ean, price and struck-through list_price in euros, rating, review_count, availability, condition, seller, release date, description, breadcrumb, images and whether the product can be added to the cart. A link that is not a product page, or a product that no longer exists, fails with an error that says so.

### How do I automatically get Micromania product on micromania.fr?

Ask an AI agent connected to Reduck to run reduck/micromania.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/micromania.fr/get-product

### Is there a micromania.fr API to get Micromania product?

You do not need one. "Get Micromania product" drives the real micromania.fr pages in a browser, so it works whether or not micromania.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns ean, sku, url, name, brand, price, images, rating, seller, currency, delivery, condition, breadcrumb, list_price, description, availability, release_date, review_count, shipping_price, can_add_to_cart.

### Do I need to be logged in to micromania.fr?

No. It only uses pages of micromania.fr that are reachable without signing in.

### Does it change anything on micromania.fr, or only read data?

It only reads. It looks things up on micromania.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/micromania.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/micromania.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/micromania.fr/get-product
