# Get Etsy product

Automatically get Etsy product on etsy.com. Get one Etsy listing: title, description, images, price, rating, shop and its option menus.

- Site: etsy.com
- Address: `reduck/etsy.com/get-product`
- Updated: 2026-12-22 (v16)
- Author: Reduck AI (reduck)

## About

Give it the listing id or link. You also get availability, the category, where it ships from, and each option such as size or color, with whether it is sold out. Use the options with the add_to_cart script. On a managed browser, set a country, or Etsy blocks the page. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/etsy.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/etsy.com/get-product
```

## Input

- `product` (string, required): Etsy listing id (e.g. 4571868333) or listing link (https://www.etsy.com/listing/...), as search-products returns it.
- `country` (string, optional): ISO country code to deliver to (NL). Must be one the listing's shop ships to. Etsy asks a postcode for some countries (US, UK): pass zipCode too.
- `zipCode` (string, optional): Postcode to deliver to (10001 in the US, SW1A 1AA in the UK), as Etsy's delivery picker takes it. Without country, for the country the page already delivers to. Ignored for a country where Etsy asks no postcode.

## Output

- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody reviewed the listing.
- `currency` (string | null, required)
- `delivery` (string | null, required): The listing's shipping line in Etsy's words (Cost to ship: $34.00, Free shipping). Null when the page shows none.
- `ships_to` (string | null, required): The place the page delivers to, in its words (Deliver to United States, 10001; Deliver to Germany). Every field is for that place. Null when the page names none.
- `condition` (null, required): Always null: the listing page shows no condition.
- `productId` (string, required)
- `availability` (string | null, required): The listing's first delivery line as the page writes it: its estimated delivery (Order today to get by Dec 17-28) or, when Etsy gives no date, its processing time (Ships out within 1–2 business days). The page draws no stock line. Null when it shows neither. Never a button's words.
- `review_count` (integer | null, required): The count of reviews that rating averages. Null when nobody reviewed the listing.
- `shipping_price` (number | null, required): The cost to ship to the place of ships_to as the page shows it; 0 when the page says shipping is free. Null when the page shows no shipping price.
- `seller` (string | null, optional): Shop name.
- `category` (array, optional)
- `listPrice` (number | null, optional): Original price when on sale.
- `sellerUrl` (string | null, optional)
- `shipsFrom` (string | null, optional): Country code the shop ships from.
- `variations` (array, optional): Option menus; pass one label per menu, in order, as add_to_cart's options.
- `description` (string | null, optional)
- `offer_availability` (string | null, optional): The availability code of the listing's offer data (schema.org), for example InStock.

## FAQ

### What does "Get Etsy product" do?

Fetch one Etsy (etsy.com) listing from its id or link: name, description, images, price and original price when on sale, currency, availability (the listing's first delivery line, such as Order today to get by Dec 18-30), shipping_price and delivery (the cost to ship, such as Cost to ship: $4.99, or 0 with Free shipping), ships_to (the place they are for, such as Deliver to United States, 10001), the listing's own rating and review count (null when the listing has no review, even when its shop has some), shop, category, where it ships from, and its option menus (size, color...) with each option's label, id and whether it is sold out, as add_to_cart takes them. Pass country (ISO code) and zipCode to read the listing for another place, as Etsy's delivery picker sets it; a country the shop does not ship to, or one where Etsy asks a postcode and none is given, fails with an error that says so. Each Etsy listing is sold by one shop. A listing that does not exist or a link that is not a listing fails with an error that says so.

### How do I automatically get Etsy product on etsy.com?

Ask an AI agent connected to Reduck to run reduck/etsy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etsy.com/get-product

### Is there a etsy.com API to get Etsy product?

You do not need one. "Get Etsy product" drives the real etsy.com pages in a browser, so it works whether or not etsy.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: country, zipCode.

### What does it return?

It returns url, name, price, images, rating, seller, category, currency, delivery, ships_to, condition, listPrice, productId, sellerUrl, shipsFrom, variations, description, availability, review_count, shipping_price, offer_availability.

### Do I need to be logged in to etsy.com?

No. It only uses pages of etsy.com that are reachable without signing in.

### Does it change anything on etsy.com, or only read data?

It only reads. It looks things up on etsy.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/etsy.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/etsy.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/etsy.com/get-product
