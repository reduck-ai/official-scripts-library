# Get Dunelm product

Automatically get Dunelm product on dunelm.com. Read one product of dunelm.com (UK) from its link or its product id: name, brand, price and the price before a discount, currency GBP, the badge ("30% Off"), pictures, description, breadcrumbs, each variant (size or colour) with its own price, stock and pictures, the delivery options with their date and cost as the page shows them, the rating, the review count and the reviews the page shows. When the link selects a variant, price and pictures are that variant's; otherwise price is the lowest of the variants, with the range as the page writes it ("£14 - £21"). zipCode sets a UK postcode: ships_to is then the location the page names, and click_and_collect the collection line of the closest store with stock. Dunelm's home delivery lines are the same for the whole UK. A postcode Dunelm does not know is refused. A product that no longer exists fails with a not found error.

- Site: dunelm.com
- Address: `reduck/dunelm.com/get-product`
- Updated: 2026-12-23 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dunelm.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dunelm.com/get-product
```

## Input

- `url` (string, optional): The product's link on dunelm.com, as Search Dunelm products returns it.
- `zipCode` (string, optional): A full UK or Jersey postcode, such as "M1 1AE". Sets the page's location, which decides the Click & Collect store. Dunelm's home delivery lines do not change with it.
- `product_id` (string, optional): Dunelm's product id (product_id of Search Dunelm products), when no url is given.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price the page shows first: the price of the variant the link selects, else the lowest price of the variants when they differ.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5, as the page rounds it. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first home delivery line with its cost, as the page writes it.
- `ships_to` (string | null, required): The location the page names once zipCode is set, in its words ("Newton St, Manchester M1 1AE, UK"). Null without zipCode, or when the product offers no Click & Collect location field: the page then names no place and its delivery is one promise for the UK.
- `condition` (string | null, required): Null: Dunelm sells new items and states no condition.
- `product_id` (string, required)
- `availability` (string | null, required): The first delivery line of the page ("On or before Wed 23 Dec £3.95"), else its collection line when zipCode is set. Null when the page shows none.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The cost of the first delivery option. 0 when the page says it is free. Null when the page shows no delivery price.
- `badge` (string | null, optional): The label above the name ("30% Off"). Null when none.
- `brand` (string | null, optional)
- `reviews` (array, optional)
- `variants` (array, optional)
- `list_price` (number | null, optional): The original price of the variant the link selects, else the lowest one the page shows. Null when none.
- `price_text` (string | null, optional): As the page writes it, a range when no variant is selected and they differ ("£14 - £21").
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `list_price_text` (string | null, optional): As the page writes it ("Original £20 - £30").
- `selected_sku_id` (string | null, optional): The variant the link selects. Null when the page opens with none selected.
- `delivery_options` (array, optional): The lines of the page's delivery panel, in its order.
- `click_and_collect` (object | null, optional): Null without zipCode, or when no store near it has the variant.

## FAQ

### What does "Get Dunelm product" do?

Read one product of dunelm.com (UK) from its link or its product id: name, brand, price and the price before a discount, currency GBP, the badge ("30% Off"), pictures, description, breadcrumbs, each variant (size or colour) with its own price, stock and pictures, the delivery options with their date and cost as the page shows them, the rating, the review count and the reviews the page shows. When the link selects a variant, price and pictures are that variant's; otherwise price is the lowest of the variants, with the range as the page writes it ("£14 - £21"). zipCode sets a UK postcode: ships_to is then the location the page names, and click_and_collect the collection line of the closest store with stock. Dunelm's home delivery lines are the same for the whole UK. A postcode Dunelm does not know is refused. A product that no longer exists fails with a not found error.

### How do I automatically get Dunelm product on dunelm.com?

Ask an AI agent connected to Reduck to run reduck/dunelm.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dunelm.com/get-product

### Is there a dunelm.com API to get Dunelm product?

You do not need one. "Get Dunelm product" drives the real dunelm.com pages in a browser, so it works whether or not dunelm.com offers an API for this.

### What information do I need to provide?

Optional: url, zipCode, product_id.

### What does it return?

It returns url, name, badge, brand, price, images, rating, reviews, currency, delivery, ships_to, variants, condition, list_price, price_text, product_id, breadcrumbs, description, availability, review_count, shipping_price, list_price_text, selected_sku_id, delivery_options, click_and_collect.

### Do I need to be logged in to dunelm.com?

No. It only uses pages of dunelm.com that are reachable without signing in.

### Does it change anything on dunelm.com, or only read data?

It only reads. It looks things up on dunelm.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dunelm.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dunelm.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dunelm.com/get-product
