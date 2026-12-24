# Get Leroy Merlin Italy product

Automatically get Leroy Merlin Italy product on leroymerlin.it. Fetch one leroymerlin.it product page from its link (as Search Leroy Merlin Italy products returns it). Returns reference, offer id, name, brand, barcode, description, pictures, price and struck-through price in euros, discount badge, price note, seller, availability, the first home-delivery line and its price (shipping_price, 0 when free), the place the page is shown for (ships_to), condition of a second-hand offer, rating, review count, breadcrumb and the technical characteristics. Pass an Italian postcode (zipCode) to see the page as the site shows it for that CAP: the site then picks its nearest store, whose stock and delivery the page shows and which ships_to names. Without it, prices are the online prices and ships_to is null. A link that is not a product page, or a product that no longer exists, fails with an error that says so. Texts are in Italian.

- Site: leroymerlin.it
- Address: `reduck/leroymerlin.it/get-product`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.it/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.it/get-product
```

## Input

- `url` (string, required): Link of a Leroy Merlin Italy product page, as in https://www.leroymerlin.it/prodotti/trapano-a-percussione-a-filo-dexter-id2-5-900w-82550081.html.
- `zipCode` (string, optional): An Italian postcode (CAP), such as 20121. The site then shows the stock and delivery of its store nearest that CAP, which ships_to names.

## Output

- `url` (string, required): The page of the product read.
- `name` (string | null, required)
- `productId` (string | null, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price to pay for one item, as the page shows it.
- `images` (array, optional)
- `rating` (number | null, optional): Average rating out of 5 beside the title. Null when nobody rated it.
- `seller` (string | null, optional): The shop that sells the offer of price, as the page names it.
- `offerId` (string | null, optional): Offer shown on the page, null when the page has no add button.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The first way the page lists to have the product delivered to an address, in Italian, with its cost. Null when the page shows none.
- `ships_to` (string | null, optional): The place the page is shown for: the store the site picked for the CAP, as the header names it, such as Rozzano (MI). Null when no place is chosen: the page then shows the online offer for all of Italy.
- `condition` (string | null, optional): The labels of a second-hand offer. Null for a new product.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price the page shows. Null when none.
- `price_note` (string | null, optional): The dates or the condition of the price, as written.
- `description` (string | null, optional)
- `availability` (string | null, optional): The first line of the page's buying block, in Italian: a store's stock line when the browser has a store, else the first delivery line. Null when the page shows none.
- `review_count` (integer | null, optional): The count beside the stars. Null when nobody rated it.
- `discount_label` (string | null, optional): The discount badge as written, for example "- 10 %".
- `shipping_price` (number | null, optional): What the delivery of the delivery line costs, in euros: 0 when it is free. Null when the page gives no amount.
- `characteristics` (array, optional)
- `offer_availability` (string | null, optional): The availability code the page's product data declares, such as InStock. The page does not show it.

## FAQ

### What does "Get Leroy Merlin Italy product" do?

Fetch one leroymerlin.it product page from its link (as Search Leroy Merlin Italy products returns it). Returns reference, offer id, name, brand, barcode, description, pictures, price and struck-through price in euros, discount badge, price note, seller, availability, the first home-delivery line and its price (shipping_price, 0 when free), the place the page is shown for (ships_to), condition of a second-hand offer, rating, review count, breadcrumb and the technical characteristics. Pass an Italian postcode (zipCode) to see the page as the site shows it for that CAP: the site then picks its nearest store, whose stock and delivery the page shows and which ships_to names. Without it, prices are the online prices and ships_to is null. A link that is not a product page, or a product that no longer exists, fails with an error that says so. Texts are in Italian.

### How do I automatically get Leroy Merlin Italy product on leroymerlin.it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.it/get-product

### Is there a leroymerlin.it API to get Leroy Merlin Italy product?

You do not need one. "Get Leroy Merlin Italy product" drives the real leroymerlin.it pages in a browser, so it works whether or not leroymerlin.it offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, gtin, name, brand, price, images, rating, seller, offerId, currency, delivery, ships_to, condition, productId, breadcrumb, list_price, price_note, description, availability, review_count, discount_label, shipping_price, characteristics, offer_availability.

### Do I need to be logged in to leroymerlin.it?

No. It only uses pages of leroymerlin.it that are reachable without signing in.

### Does it change anything on leroymerlin.it, or only read data?

It only reads. It looks things up on leroymerlin.it and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.it/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.it/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.it/get-product
