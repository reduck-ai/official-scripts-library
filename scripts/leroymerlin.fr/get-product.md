# Get Leroy Merlin product

Automatically get Leroy Merlin product on leroymerlin.fr. Get the details of one Leroy Merlin France product: price in euros, availability and technical characteristics.

- Site: leroymerlin.fr
- Address: `reduck/leroymerlin.fr/get-product`
- Updated: 2026-12-07 (v8)
- Author: Reduck AI (reduck)

## About

Give it a product link, for example from the Search Leroy Merlin products script. You get the reference, name, brand, barcode, description, image, rating and review count. The price and availability are those of the store chosen in the browser, or the online price when no store is chosen. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.fr/get-product
```

## Input

- `url` (string, required): Link of a Leroy Merlin product page, as in https://www.leroymerlin.fr/produits/vis-acier-tete-fraisee-pozidriv-standers-4-x-l-50-mm-82231854.html.

## Output

- `url` (string, required): The page of the product read.
- `gtin` (string | null, required)
- `name` (string | null, required)
- `brand` (string | null, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): The product's average rating out of 5, as the page shows it beside the title. Null when nobody rated it.
- `offerId` (string | null, required): Offer shown on the page, null when the page has no add button.
- `currency` (string | null, required)
- `condition` (null, required): Always null: the page shows no condition.
- `productId` (string | null, required)
- `breadcrumb` (array, required)
- `description` (string | null, required)
- `availability` (string | null, required): The first line of the page's "Comment l'obtenir ?" block, in the site's words: a store's stock line when the browser has chosen a store, else the first delivery line, such as "en 4 jours ouvrés en point relais ou locker dès 1,90 €". Null when the page shows none.
- `review_count` (integer | null, required): The count the page shows beside the stars ("135 avis" is 135). Null when nobody rated it.
- `characteristics` (array, required)
- `offer_availability` (string | null, required): The availability code the page's product data declares, such as OnlineOnly or InStock. The page does not show it.

## FAQ

### What does "Get Leroy Merlin product" do?

Fetch one leroymerlin.fr product page from its link (as Search Leroy Merlin products returns it). Returns reference, offer id, name, brand, barcode, description, image, price in euros, availability, rating, review count, breadcrumb and the technical characteristics. The price and availability are those the site shows for the browser's current store, or the online price when no store is chosen. A link that is not a product page, or a product that no longer exists, fails with an error that says so. On a managed browser, set the country to FR: Leroy Merlin blocks the product page from a datacenter address.

### How do I automatically get Leroy Merlin product on leroymerlin.fr?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.fr/get-product

### Is there a leroymerlin.fr API to get Leroy Merlin product?

You do not need one. "Get Leroy Merlin product" drives the real leroymerlin.fr pages in a browser, so it works whether or not leroymerlin.fr offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, gtin, name, brand, price, images, rating, offerId, currency, condition, productId, breadcrumb, description, availability, review_count, characteristics, offer_availability.

### Do I need to be logged in to leroymerlin.fr?

No. It only uses pages of leroymerlin.fr that are reachable without signing in.

### Does it change anything on leroymerlin.fr, or only read data?

It only reads. It looks things up on leroymerlin.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.fr/get-product
