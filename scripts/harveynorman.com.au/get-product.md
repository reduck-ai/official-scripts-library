# Get Harvey Norman Australia product

Automatically get Harvey Norman Australia product on harveynorman.com.au. Read one product of Harvey Norman Australia (harveynorman.com.au) from its URL or its id (as Search Harvey Norman Australia products returns them): name, SKU, barcode, brand, price in Australian dollars, the offer label beside the price as the shop writes it (for example "SAVE $335") with its terms, the badge, the bonus offer, the pictures of its gallery, rating and review count, description, contents of the box, specifications, category path, and its other sizes or colours with their own id and price. zipCode, an Australian postcode, sets the place as the page's own picker does (Sydney, 2000 without it): ships_to names the place, delivery and shipping_price are the delivery line and its cost, and pickup lists the stores nearby with their stock. The shop shows no price before a discount, so list_price is null. A product with "Contact us for price" has a null price and shows no delivery. A product that is gone fails with cause not_found, a postcode the shop does not know with cause bad_place.

- Site: harveynorman.com.au
- Address: `reduck/harveynorman.com.au/get-product`
- Updated: 2026-12-25 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/harveynorman.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/harveynorman.com.au/get-product
```

## Input

- `id` (string, optional): The product's id, from search-products, list_deals or variants, e.g. dyson-cyclone-v10-cordless-vacuum-copper.
- `url` (string, optional): The product's page, e.g. https://www.harveynorman.com.au/dyson-cyclone-v10-cordless-vacuum-copper.html. Give url or id.
- `zipCode` (string, optional): The Australian postcode to deliver to, e.g. 3000. The first suburb the shop's picker offers for it is chosen (Sydney for 2000).

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Null when the page says "Contact us for price".
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required)
- `condition` (string | null, required): Null: the page states none.
- `availability` (string | null, required): The page's stock line, else the first store or delivery line the shopper can use for the place, else the first line that says it is unavailable.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `sku` (string | null, optional)
- `deal` (string | null, optional)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `pickup` (array, optional)
- `barcode` (string | null, optional)
- `cashback` (string | null, optional)
- `variants` (array, optional)
- `highlight` (string | null, optional)
- `breadcrumb` (array, optional)
- `deal_terms` (string | null, optional)
- `in_the_box` (string | null, optional)
- `list_price` (number | null, optional): Null: the shop shows none. deal gives the saving when the shop writes it.
- `bonus_offer` (string | null, optional)
- `description` (string | null, optional)
- `specifications` (array, optional)
- `short_description` (string | null, optional)

## FAQ

### What does "Get Harvey Norman Australia product" do?

Read one product of Harvey Norman Australia (harveynorman.com.au) from its URL or its id (as Search Harvey Norman Australia products returns them): name, SKU, barcode, brand, price in Australian dollars, the offer label beside the price as the shop writes it (for example "SAVE $335") with its terms, the badge, the bonus offer, the pictures of its gallery, rating and review count, description, contents of the box, specifications, category path, and its other sizes or colours with their own id and price. zipCode, an Australian postcode, sets the place as the page's own picker does (Sydney, 2000 without it): ships_to names the place, delivery and shipping_price are the delivery line and its cost, and pickup lists the stores nearby with their stock. The shop shows no price before a discount, so list_price is null. A product with "Contact us for price" has a null price and shows no delivery. A product that is gone fails with cause not_found, a postcode the shop does not know with cause bad_place.

### How do I automatically get Harvey Norman Australia product on harveynorman.com.au?

Ask an AI agent connected to Reduck to run reduck/harveynorman.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harveynorman.com.au/get-product

### Is there a harveynorman.com.au API to get Harvey Norman Australia product?

You do not need one. "Get Harvey Norman Australia product" drives the real harveynorman.com.au pages in a browser, so it works whether or not harveynorman.com.au offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, sku, url, deal, name, badge, brand, price, images, pickup, rating, barcode, cashback, currency, delivery, ships_to, variants, condition, highlight, breadcrumb, deal_terms, in_the_box, list_price, bonus_offer, description, availability, review_count, shipping_price, specifications, short_description.

### Do I need to be logged in to harveynorman.com.au?

No. It only uses pages of harveynorman.com.au that are reachable without signing in.

### Does it change anything on harveynorman.com.au, or only read data?

It only reads. It looks things up on harveynorman.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/harveynorman.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/harveynorman.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/harveynorman.com.au/get-product
