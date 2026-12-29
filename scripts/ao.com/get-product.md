# Get AO.com product

Automatically get AO.com product on ao.com. Read one AO.com product (UK electricals) from its URL, as search-products or list_deals give it: id (AO's product code), mpn, url, name, brand, category, colour, description, price (non-member price) and list_price (the price the page strikes through), member_price (AO member price), coupon (the promotions that need a discount code, with their condition and code), promotions (every promotion the page lists: sale, code, gift, warranty), currency (GBP), images, availability (the stock line, for example "Available"), rating out of 5 and review_count, condition, shipping_price (what delivery adds to the non-member price, 0 when free), delivery (the delivery line, for example "From tomorrow, Sat 19th December"), the other colours of the product as variants, and its specifications. zipCode sets a UK postcode: ships_to then names it, and delivery and shipping_price are the first date AO offers there ("Mon 28th Dec £30"), or what AO says when it cannot deliver or shows no date. AO takes a postcode only for the products it delivers itself (large appliances, TVs): for the others, ships_to is null and delivery is AO's promise for the UK. When AO's postcode check does not load, ships_to, delivery and shipping_price are null. The list of reviews is not returned: AO loads them from its review provider, not from the page. When the URL leads to no product, or the postcode does not exist, the run fails with a user error.

- Site: ao.com
- Address: `reduck/ao.com/get-product`
- Updated: 2026-12-28 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/ao.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/ao.com/get-product
```

## Input

- `url` (string, required): The product's page, as url of search-products or list_deals, for example https://ao.com/product/mc55251d-fridgemaster-fridge-freezer-white-108039-28.aspx.
- `zipCode` (string, optional): A full UK postcode to deliver to, for example BL6 4SD. delivery and shipping_price are then for that postcode. AO takes one only for the products it delivers itself (large appliances, TVs); for the others ships_to stays null.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The non-member price, in pounds.
- `coupon` (string | null, required): The promotions of the page that need a discount code, in its words, with what the code saves, its condition and the code ("Save £40 when you spend over £599 on any two large appliances in the same transaction Simply add both products to your basket and use discount code SAVE40"). A code can take money off another product bought with this one: its words say so. Null when the page shows no code.
- `images` (array, required)
- `rating` (number | null, required): Out of 5.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line. With a postcode, the first date AO offers there with its price, or what AO says when it shows no date for that postcode. Null when AO's postcode check did not load.
- `ships_to` (string | null, required): The postcode delivery and shipping_price are for. Null when the page names no place: delivery is then AO's promise for the UK, or null when a postcode was given and AO's check of it did not load.
- `condition` (string | null, required): Null: AO states no condition for a new product.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What delivery adds to the non-member price, 0 when free. With a postcode, the price of the first date AO offers there; null when AO shows none for it.
- `mpn` (string | null, optional)
- `brand` (string | null, optional)
- `colour` (string | null, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `variants` (array, optional): The pages of the same product in its other colours.
- `list_price` (number | null, optional): The Was or RRP price the page strikes through.
- `promotions` (array, optional): Every promotion the page lists, in its words: sale, discount code, free gift, longer warranty.
- `description` (string | null, optional)
- `member_price` (number | null, optional)
- `specifications` (array, optional)

## FAQ

### What does "Get AO.com product" do?

Read one AO.com product (UK electricals) from its URL, as search-products or list_deals give it: id (AO's product code), mpn, url, name, brand, category, colour, description, price (non-member price) and list_price (the price the page strikes through), member_price (AO member price), coupon (the promotions that need a discount code, with their condition and code), promotions (every promotion the page lists: sale, code, gift, warranty), currency (GBP), images, availability (the stock line, for example "Available"), rating out of 5 and review_count, condition, shipping_price (what delivery adds to the non-member price, 0 when free), delivery (the delivery line, for example "From tomorrow, Sat 19th December"), the other colours of the product as variants, and its specifications. zipCode sets a UK postcode: ships_to then names it, and delivery and shipping_price are the first date AO offers there ("Mon 28th Dec £30"), or what AO says when it cannot deliver or shows no date. AO takes a postcode only for the products it delivers itself (large appliances, TVs): for the others, ships_to is null and delivery is AO's promise for the UK. When AO's postcode check does not load, ships_to, delivery and shipping_price are null. The list of reviews is not returned: AO loads them from its review provider, not from the page. When the URL leads to no product, or the postcode does not exist, the run fails with a user error.

### How do I automatically get AO.com product on ao.com?

Ask an AI agent connected to Reduck to run reduck/ao.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ao.com/get-product

### Is there a ao.com API to get AO.com product?

You do not need one. "Get AO.com product" drives the real ao.com pages in a browser, so it works whether or not ao.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: zipCode.

### What does it return?

It returns id, mpn, url, name, brand, price, colour, coupon, images, rating, seller, category, currency, delivery, in_stock, ships_to, variants, condition, list_price, promotions, description, availability, member_price, review_count, shipping_price, specifications.

### Do I need to be logged in to ao.com?

No. It only uses pages of ao.com that are reachable without signing in.

### Does it change anything on ao.com, or only read data?

It only reads. It looks things up on ao.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/ao.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/ao.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/ao.com/get-product
