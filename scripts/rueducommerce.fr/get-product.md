# Get Rue du Commerce product

Automatically get Rue du Commerce product on rueducommerce.fr. Read a Rue du Commerce product: name, brand, price in euros, seller, availability and condition.

- Site: rueducommerce.fr
- Address: `reduck/rueducommerce.fr/get-product`
- Updated: 2026-12-16 (v5)
- Author: Reduck AI (reduck)

## About

Give it a product link or id. Use it to check a price or a seller before you buy. It also gives the images, categories and the offer id that puts the product in the cart. A link that is not a product page is refused. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/rueducommerce.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/rueducommerce.fr/get-product
```

## Input

- `product` (string, required): A www.rueducommerce.fr/p/<id>.html link, or the product id from search-products (for example r25109147605). A link with an offerId, as the site's search writes it, gives that offer.

## Output

- `url` (string, required): The page that was read. It has no offerId when the offer of the link is no longer sold: the other fields are then those of the product's main offer.
- `name` (string | null, required)
- `price` (number | null, required)
- `offerId` (string | null, required): Offer id to pass to add_to_cart. Null when the page has no add-to-cart button.
- `productId` (string, required)
- `mpn` (string | null, optional)
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `images` (array, optional)
- `seller` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The home delivery line, in French: its date, when the page gives one, then its cost (Livré entre vendredi 18/12 et samedi 19/12 - Livraison offerte). Null when the page shows none, as for a sold-out product.
- `condition` (string | null, optional): The condition the page shows, in French, with its grade when there is one, for example Neuf or Reconditionné - Bon état.
- `categories` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the offer, in French as the page writes it, for example En stock, 1 seul(e) en stock !, En stock dans 7/15 jours, Dispo Fournisseur or Rupture (sold out).
- `isMarketplace` (boolean | null, optional)
- `shipping_price` (number | null, optional): What home delivery adds to price, in euros. 0 when the page says delivery is free. Null when the page shows no delivery price, as for a sold-out product.
- `product_condition` (string | null, optional): The schema.org condition the page declares in its data: NewCondition, RefurbishedCondition or UsedCondition.
- `schema_availability` (string | null, optional): The schema.org availability the page declares in its data, for example InStock, BackOrder or OutOfStock. It can be InStock for a marketplace offer that the page shows as sold out: availability is the one to trust.

## FAQ

### What does "Get Rue du Commerce product" do?

Reads a rueducommerce.fr product page from its link or product id and returns its name, brand, price in euros, seller, availability, condition and home delivery line in the page's words (French), delivery price, images, categories and the offer id used to add it to the cart. A link with an offerId gives that offer, for example a refurbished one. A link that is not a product page is refused.

### How do I automatically get Rue du Commerce product on rueducommerce.fr?

Ask an AI agent connected to Reduck to run reduck/rueducommerce.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rueducommerce.fr/get-product

### Is there a rueducommerce.fr API to get Rue du Commerce product?

You do not need one. "Get Rue du Commerce product" drives the real rueducommerce.fr pages in a browser, so it works whether or not rueducommerce.fr offers an API for this.

### What information do I need to provide?

Required: product.

### What does it return?

It returns mpn, sku, url, gtin, name, brand, price, images, seller, offerId, currency, delivery, condition, productId, categories, description, availability, isMarketplace, shipping_price, product_condition, schema_availability.

### Do I need to be logged in to rueducommerce.fr?

No. It only uses pages of rueducommerce.fr that are reachable without signing in.

### Does it change anything on rueducommerce.fr, or only read data?

It only reads. It looks things up on rueducommerce.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/rueducommerce.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/rueducommerce.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/rueducommerce.fr/get-product
