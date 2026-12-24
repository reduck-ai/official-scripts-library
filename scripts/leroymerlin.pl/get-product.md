# Get Leroy Merlin Poland product

Automatically get Leroy Merlin Poland product on leroymerlin.pl. Fetch one leroymerlin.pl product page from its link (as Search Leroy Merlin Poland products returns it). Returns reference, offer id, name, brand, barcode, description, pictures, price in złoty (PLN) of the pack or the piece, the price per m², litre or kilogram beside it, struck-through price, discount badge, price note, seller, availability, the first home-delivery line and its price (shipping_price, 0 when free), condition of a second-hand offer, rating, review count, breadcrumb and the technical characteristics. Pass a Polish postcode as zipCode to get the stock, pickup and delivery lines for the Leroy Merlin store nearest to it, which ships_to names; without it, the lines are for the whole of Poland. An unknown postcode, a link that is not a product page, or a product that no longer exists fails with an error that says so. Texts are in Polish.

- Site: leroymerlin.pl
- Address: `reduck/leroymerlin.pl/get-product`
- Updated: 2026-12-23 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/leroymerlin.pl/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pl/get-product
```

## Input

- `url` (string, required): Link of a Leroy Merlin Poland product page, as in https://www.leroymerlin.pl/produkty/wiertarka-udarowa-bosch-easyimpact-600w-85031145.html.
- `zipCode` (string, optional): A Polish postcode, for example 30-001. The site then shows stock, pickup and delivery for the Leroy Merlin store nearest to it, which ships_to names. When no store is near, the site keeps its lines for the whole country. Without it, the site's own choice.

## Output

- `url` (string, required): The page of the product read.
- `name` (string | null, required)
- `productId` (string | null, required)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price to pay for one item. For a product sold by the pack and priced per m², the price of the pack.
- `images` (array, optional)
- `rating` (number | null, optional): Average rating out of 5 beside the title. Null when nobody rated it.
- `seller` (string | null, optional): The shop that sells the offer of price, as the page names it.
- `offerId` (string | null, optional): Offer shown on the page, null when the page has no add button.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The first way the page lists to have the product delivered to a home address, in Polish, with its cost, such as "W 3 dni robocze do domu od 8,99 zł". Null when the page shows none.
- `ships_to` (string | null, optional): The place the page names for its stock, pickup and delivery lines: the chosen Leroy Merlin store, such as "Kraków Czyżyny", else the area of its delivery, "Dostawa na terenie Polski". Null when the page names neither.
- `condition` (string | null, optional): The labels of a second-hand offer. Null for a new product.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price of what price buys. Null when none.
- `price_note` (string | null, optional): The dates or the condition of the price, as written.
- `unit_price` (string | null, optional): The price per m², litre, kilogram or other unit the page shows beside price, as written.
- `description` (string | null, optional)
- `availability` (string | null, optional): The first line of the page's buying block about a way to get the item, in Polish, such as "Za 2 godz. bezpłatnie w sklepie" or "2 na stanie w sklepie Kraków Modlniczka". Null when the page shows none.
- `review_count` (integer | null, optional): The count beside the stars ("37 opinie" is 37). Null when nobody rated it.
- `discount_label` (string | null, optional): The discount badge as written.
- `shipping_price` (number | null, optional): What the delivery of the delivery line costs, in PLN: 0 when it is free. Null when the page's figure for it is not the amount shown.
- `characteristics` (array, optional)
- `unit_list_price` (string | null, optional): The struck-through price per unit, as written.
- `offer_availability` (string | null, optional): The availability code the page's product data declares, such as InStock. The page does not show it.

## FAQ

### What does "Get Leroy Merlin Poland product" do?

Fetch one leroymerlin.pl product page from its link (as Search Leroy Merlin Poland products returns it). Returns reference, offer id, name, brand, barcode, description, pictures, price in złoty (PLN) of the pack or the piece, the price per m², litre or kilogram beside it, struck-through price, discount badge, price note, seller, availability, the first home-delivery line and its price (shipping_price, 0 when free), condition of a second-hand offer, rating, review count, breadcrumb and the technical characteristics. Pass a Polish postcode as zipCode to get the stock, pickup and delivery lines for the Leroy Merlin store nearest to it, which ships_to names; without it, the lines are for the whole of Poland. An unknown postcode, a link that is not a product page, or a product that no longer exists fails with an error that says so. Texts are in Polish.

### How do I automatically get Leroy Merlin Poland product on leroymerlin.pl?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pl/get-product

### Is there a leroymerlin.pl API to get Leroy Merlin Poland product?

You do not need one. "Get Leroy Merlin Poland product" drives the real leroymerlin.pl pages in a browser, so it works whether or not leroymerlin.pl offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns url, gtin, name, brand, price, images, rating, seller, offerId, currency, delivery, ships_to, condition, productId, breadcrumb, list_price, price_note, unit_price, description, availability, review_count, discount_label, shipping_price, characteristics, unit_list_price, offer_availability.

### Do I need to be logged in to leroymerlin.pl?

No. It only uses pages of leroymerlin.pl that are reachable without signing in.

### Does it change anything on leroymerlin.pl, or only read data?

It only reads. It looks things up on leroymerlin.pl and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/leroymerlin.pl/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/leroymerlin.pl/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/leroymerlin.pl/get-product
