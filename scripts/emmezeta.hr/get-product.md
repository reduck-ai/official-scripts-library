# Get an Emmezeta product

Automatically get an Emmezeta product on emmezeta.hr. Read one product of the Emmezeta (emmezeta.hr) webshop from its link or its product code (Kod): name, brand, price in euros, the struck price of a clearance, the Klub member price and its conditions, the earlier reference price, all pictures, stock badge, the delivery line the page shows, whether it can be bought online, its specifications and description. The site shows no ratings or reviews. A link or code that leads to no product fails with cause "not_found".

- Site: emmezeta.hr
- Address: `reduck/emmezeta.hr/get-product`
- Updated: 2026-12-25 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/emmezeta.hr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/emmezeta.hr/get-product
```

## Input

- `sku` (string, optional): The product code (Kod), as search-products returns it. Give url or sku.
- `url` (string, optional): The product's link on emmezeta.hr, as search-products returns it.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price any shopper pays, as the page shows it first. A Klub price for members is in deal and offers.
- `images` (array, required)
- `rating` (number | null, required): Emmezeta shows no ratings: always null.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, e.g. the expected delivery dates.
- `ships_to` (string | null, required): The place the page names for its delivery line. Emmezeta names none, as it delivers across Croatia with one promise: always null.
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required): Emmezeta shows no reviews: always null.
- `shipping_price` (number | null, required): Null: the page gives delivery prices as a table by product type, not one figure.
- `deal` (object | null, optional)
- `brand` (string | null, optional)
- `badges` (array, optional)
- `offers` (array, optional)
- `barcode` (string | null, optional)
- `categories` (array, optional)
- `list_price` (number | null, optional): The struck price, when a discount open to all shoppers applies (a clearance). Null otherwise.
- `description` (string | null, optional)
- `buyable_online` (boolean, optional)
- `specifications` (array, optional)
- `lowest_price_before` (number | null, optional): The reference price the page shows as "Cijena na <date>".
- `lowest_price_before_date` (string | null, optional)

## FAQ

### What does "Get an Emmezeta product" do?

Read one product of the Emmezeta (emmezeta.hr) webshop from its link or its product code (Kod): name, brand, price in euros, the struck price of a clearance, the Klub member price and its conditions, the earlier reference price, all pictures, stock badge, the delivery line the page shows, whether it can be bought online, its specifications and description. The site shows no ratings or reviews. A link or code that leads to no product fails with cause "not_found".

### How do I automatically get an Emmezeta product on emmezeta.hr?

Ask an AI agent connected to Reduck to run reduck/emmezeta.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emmezeta.hr/get-product

### Is there a emmezeta.hr API to get an Emmezeta product?

You do not need one. "Get an Emmezeta product" drives the real emmezeta.hr pages in a browser, so it works whether or not emmezeta.hr offers an API for this.

### What information do I need to provide?

Optional: sku, url.

### What does it return?

It returns sku, url, deal, name, brand, price, badges, images, offers, rating, barcode, currency, delivery, ships_to, condition, categories, list_price, description, availability, review_count, buyable_online, shipping_price, specifications, lowest_price_before, lowest_price_before_date.

### Do I need to be logged in to emmezeta.hr?

No. It only uses pages of emmezeta.hr that are reachable without signing in.

### Does it change anything on emmezeta.hr, or only read data?

It only reads. It looks things up on emmezeta.hr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/emmezeta.hr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/emmezeta.hr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/emmezeta.hr/get-product
