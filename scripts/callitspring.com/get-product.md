# Get Call It Spring product

Automatically get Call It Spring product on callitspring.com. Get one product of Call It Spring's Canadian online store (callitspring.com) from its URL or handle: name and style line, price in Canadian dollars, price before the discount, labels (for example "Final Sale"), badge, pictures, colours with their links, sizes with their stock, stock or delivery line, standard delivery price, returns, description, features, fit advice and category path. Each colour is a product of its own. Pass size to read the stock line of that size (for example "Hurry! Less than 5 in stock"). Pass zipCode, a Canadian postal code, to look up the stores near it as the page's store finder does: store_availability lists them with the stock line of each and the distance. For shoes the finder needs a size as well, otherwise store_availability is null; bags need none. The store ships to addresses in Canada only, at one price for the whole country, and shows no ratings or reviews. French product links work too, and return French text. A product or a size that does not exist is refused with a clear error.

- Site: callitspring.com
- Address: `reduck/callitspring.com/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/callitspring.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/callitspring.com/get-product
```

## Input

- `url` (string, required): The product's URL, for example https://www.callitspring.com/products/cassi-black, or its handle (cassi-black), as Search Call It Spring products returns them.
- `size` (string, optional): A size as the page writes it, for example "8" or "8.5". The stock line is then the one of this size.
- `zipCode` (string, optional): A Canadian postal code, for example "M5B 2H1": the stores near it, with their stock. Shoes need a size too.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (null, required): Null: the store shows no coupon or promo code on its product pages.
- `handle` (string, required)
- `images` (array, required)
- `rating` (number | null, required): Null: the store shows no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The place the page's store finder names for zipCode, for example "M5B 2H1, ON". Null without zipCode: the delivery line is then the same for all of Canada.
- `condition` (string | null, required): Null: the page states none (the store sells new products).
- `list_price` (number | null, required): The struck-through price before the discount. Null when the page shows none.
- `availability` (string | null, required): The page's stock line for the size asked for, or for a product with one size ("Sold Out", "Hurry! Less than 5 in stock"), else its delivery line. sizes says which sizes are in stock.
- `review_count` (integer | null, required): Null: the store shows no reviews.
- `shipping_price` (number | null, required): The price of standard delivery in the delivery line. Null when it depends on a condition.
- `store_availability` (array | null, required): The stores the finder lists for zipCode, in its order. Null without zipCode, or without a size for a product that has sizes. Empty when it finds no store.
- `fit` (string | null, optional)
- `badge` (string | null, optional): The badge on the picture, for example "Bestseller".
- `color` (string | null, optional)
- `label` (string | null, optional): The label above the name, for example "Final Sale" or "Sold Out".
- `sizes` (array, optional): Every size of the product. Empty for a product with one size, such as a bag.
- `colors` (array, optional)
- `details` (array, optional): The lists of the product details, for example Features and Measurements.
- `returns` (string | null, optional)
- `subtitle` (string | null, optional): The line under the name, for example "Chelsea booties, Block heel".
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `price_badge` (string | null, optional): The badge beside the price, for example "Sale".
- `installments` (string | null, optional)
- `label_detail` (string | null, optional): The text beside the label, for example "This item cannot be returned".
- `selected_size` (string | null, optional)

## FAQ

### What does "Get Call It Spring product" do?

Get one product of Call It Spring's Canadian online store (callitspring.com) from its URL or handle: name and style line, price in Canadian dollars, price before the discount, labels (for example "Final Sale"), badge, pictures, colours with their links, sizes with their stock, stock or delivery line, standard delivery price, returns, description, features, fit advice and category path. Each colour is a product of its own. Pass size to read the stock line of that size (for example "Hurry! Less than 5 in stock"). Pass zipCode, a Canadian postal code, to look up the stores near it as the page's store finder does: store_availability lists them with the stock line of each and the distance. For shoes the finder needs a size as well, otherwise store_availability is null; bags need none. The store ships to addresses in Canada only, at one price for the whole country, and shows no ratings or reviews. French product links work too, and return French text. A product or a size that does not exist is refused with a clear error.

### How do I automatically get Call It Spring product on callitspring.com?

Ask an AI agent connected to Reduck to run reduck/callitspring.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callitspring.com/get-product

### Is there a callitspring.com API to get Call It Spring product?

You do not need one. "Get Call It Spring product" drives the real callitspring.com pages in a browser, so it works whether or not callitspring.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: size, zipCode.

### What does it return?

It returns id, fit, url, name, badge, color, label, price, sizes, colors, coupon, handle, images, rating, details, returns, currency, delivery, ships_to, subtitle, condition, breadcrumb, highlights, list_price, price_text, description, price_badge, availability, installments, label_detail, review_count, selected_size, shipping_price, store_availability.

### Do I need to be logged in to callitspring.com?

No. It only uses pages of callitspring.com that are reachable without signing in.

### Does it change anything on callitspring.com, or only read data?

It only reads. It looks things up on callitspring.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/callitspring.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/callitspring.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/callitspring.com/get-product
