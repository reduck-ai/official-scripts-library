# Get Celine product

Automatically get Celine product on celine.com. Read one product of Celine (celine.com), the French fashion house, from its link or its reference, as Search Celine products returns them. Returns its name, price and currency, pictures, stock line, delivery line and price, colour and the other colours, every size with its stock, the other sizes of a bag, description, details and category path. country reads the store of another country that Celine's country picker lists, with its price, currency and language; without it, the store of the link is used, or Japan for a reference alone. zipCode asks the page's delivery form for a postcode of that country: delivery_options then lists each way to deliver with its date and price, and ships_to names the postcode. The form needs a size: the one given at the end of the reference (366475189C.01OP.37), else the first in stock. A product that cannot be bought online has no delivery. Some products show no price: price is then null. Celine shows no ratings or reviews. A product the store does not have fails with cause not_found, and a postcode the form does not accept with cause bad_place.

- Site: celine.com
- Address: `reduck/celine.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/celine.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/celine.com/get-product
```

## Input

- `url` (string, required): The product's link on celine.com, or its reference: 188423BF4.38NO, or 366475189C.01OP.37 for one size.
- `country` (string, optional): A country code (FR) to read the product in the store of that country, with delivery there. Default: the store of the link, else JP.
- `zipCode` (string, optional): A postcode of the store's country, for its delivery dates and prices.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Null when the page shows no price.
- `coupon` (string | null, required): What to do to pay less than the price. Null: Celine shows none on its products.
- `images` (array, required)
- `rating` (number | null, required): Null: Celine shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line of the page, or the first way to deliver to the postcode given.
- `ships_to` (string | null, required): The country the page names, with the postcode given.
- `condition` (string | null, required)
- `list_price` (number | null, required): The price before a discount that the page strikes through. Null when it strikes none.
- `availability` (string | null, required): The stock line, else the delivery line. Null when the page shows neither, as for a product out of stock that only offers an alert.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): What delivery adds to the price. 0 when the page says that it is free.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional): Empty for a product with one size.
- `colors` (array, optional)
- `notice` (string | null, optional): The message at the top of the store, for example about delivery at holidays.
- `details` (array, optional)
- `size_note` (string | null, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional): The price as the page writes it.
- `description` (string | null, optional)
- `other_sizes` (array, optional): The same model in another size, sold as a product of its own.
- `can_buy_online` (boolean, optional)
- `delivery_options` (array, optional): Each way to get the product at the postcode given, store pickup included. Empty without a postcode.

## FAQ

### What does "Get Celine product" do?

Read one product of Celine (celine.com), the French fashion house, from its link or its reference, as Search Celine products returns them. Returns its name, price and currency, pictures, stock line, delivery line and price, colour and the other colours, every size with its stock, the other sizes of a bag, description, details and category path. country reads the store of another country that Celine's country picker lists, with its price, currency and language; without it, the store of the link is used, or Japan for a reference alone. zipCode asks the page's delivery form for a postcode of that country: delivery_options then lists each way to deliver with its date and price, and ships_to names the postcode. The form needs a size: the one given at the end of the reference (366475189C.01OP.37), else the first in stock. A product that cannot be bought online has no delivery. Some products show no price: price is then null. Celine shows no ratings or reviews. A product the store does not have fails with cause not_found, and a postcode the form does not accept with cause bad_place.

### How do I automatically get Celine product on celine.com?

Ask an AI agent connected to Reduck to run reduck/celine.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celine.com/get-product

### Is there a celine.com API to get Celine product?

You do not need one. "Get Celine product" drives the real celine.com pages in a browser, so it works whether or not celine.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country, zipCode.

### What does it return?

It returns id, url, name, brand, color, price, sizes, colors, coupon, images, notice, rating, details, currency, delivery, ships_to, condition, size_note, breadcrumb, list_price, price_text, description, other_sizes, availability, review_count, can_buy_online, shipping_price, delivery_options.

### Do I need to be logged in to celine.com?

No. It only uses pages of celine.com that are reachable without signing in.

### Does it change anything on celine.com, or only read data?

It only reads. It looks things up on celine.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/celine.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/celine.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/celine.com/get-product
