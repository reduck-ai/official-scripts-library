# Get Leroy Merlin Portugal product

Automatically get Leroy Merlin Portugal product on leroymerlin.pt. Fetch one leroymerlin.pt product page from its link (as Search Leroy Merlin Portugal products returns it). Returns reference, offer id, name, brand, barcode, description, pictures, price and struck-through price in euros, discount badge, price note, seller, availability, the first home-delivery line and its price (shipping_price, 0 when free), condition of a second-hand offer, rating, review count, breadcrumb and the technical characteristics. Prices are the online prices, or those of the browser's store when the site picks one. A link that is not a product page, or a product that no longer exists, fails with an error that says so. Texts are in Portuguese.

- Site: leroymerlin.pt
- Address: `reduck/leroymerlin.pt/get-product`
- Updated: 2026-12-20 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.pt/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pt/get-product
```

## Input

- `url` (string, required): Link of a Leroy Merlin Portugal product page, as in https://www.leroymerlin.pt/produtos/berbequim-com-fio-500-w-practyl-83085630.html.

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
- `delivery` (string | null, optional): The first way the page lists to have the product delivered to an address, in Portuguese, with its cost, such as "2 dias úteis ao domicílio por 3,90 €". Null when the page shows none.
- `condition` (string | null, optional): The labels of a second-hand offer. Null for a new product.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price the page shows. Null when none.
- `price_note` (string | null, optional): The dates or the condition of the price, as written.
- `description` (string | null, optional)
- `availability` (string | null, optional): The first line of the page's buying block, in Portuguese: a store's stock line when the site picked a store ("2 unidades disponíveis em Telheiras Compact"), else the first delivery line. Null when the page shows none.
- `review_count` (integer | null, optional): The count beside the stars ("808 avaliações" is 808). Null when nobody rated it.
- `discount_label` (string | null, optional): The discount badge as written, for example "- 25 %".
- `shipping_price` (number | null, optional): What the delivery of the delivery line costs, in euros: 0 when it is free. Null when the page gives no amount.
- `characteristics` (array, optional)
- `offer_availability` (string | null, optional): The availability code the page's product data declares, such as InStock. The page does not show it.

## FAQ

### What does "Get Leroy Merlin Portugal product" do?

Fetch one leroymerlin.pt product page from its link (as Search Leroy Merlin Portugal products returns it). Returns reference, offer id, name, brand, barcode, description, pictures, price and struck-through price in euros, discount badge, price note, seller, availability, the first home-delivery line and its price (shipping_price, 0 when free), condition of a second-hand offer, rating, review count, breadcrumb and the technical characteristics. Prices are the online prices, or those of the browser's store when the site picks one. A link that is not a product page, or a product that no longer exists, fails with an error that says so. Texts are in Portuguese.

### How do I automatically get Leroy Merlin Portugal product on leroymerlin.pt?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pt/get-product

### Is there a leroymerlin.pt API to get Leroy Merlin Portugal product?

You do not need one. "Get Leroy Merlin Portugal product" drives the real leroymerlin.pt pages in a browser, so it works whether or not leroymerlin.pt offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns url, gtin, name, brand, price, images, rating, seller, offerId, currency, delivery, condition, productId, breadcrumb, list_price, price_note, description, availability, review_count, discount_label, shipping_price, characteristics, offer_availability.

### Do I need to be logged in to leroymerlin.pt?

No. It only uses pages of leroymerlin.pt that are reachable without signing in.

### Does it change anything on leroymerlin.pt, or only read data?

It only reads. It looks things up on leroymerlin.pt and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pt/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pt/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.pt/get-product
