# Get Columbia Canada product

Automatically get Columbia Canada product on columbiasportswear.ca. Read one product of Columbia Sportswear's Canadian store (columbiasportswear.ca, in English) from its link or its id: name, price and price before the discount for the colour shown, pictures, colours with their own prices, every size and colour with its stock, the Big, Tall or Plus versions, description, features, specifications, rating, review count and the first reviews. A link with ?color= opens that colour; without it, the store picks the colour, whose name is in color. price is the price of that colour: the others are in colors. delivery is the first line of the page's shipping panel, and delivery_options the options it lists. The store shows no delivery price and no place on a product. availability is the store's sold-out words when nothing can be ordered, else the delivery line; variants says which sizes can be ordered. unread_parts names a part of the page (shipping, reviews) that the run could not read. Prices are in Canadian dollars. A product that no longer exists is refused with an error.

- Site: columbiasportswear.ca
- Address: `reduck/columbiasportswear.ca/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/columbiasportswear.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/columbiasportswear.ca/get-product
```

## Input

- `url` (string, required): The product's link on www.columbiasportswear.ca, with ?color= to choose a colour, or its id alone, such as 1738151: url or id of a result of Search Columbia Canada products.

## Output

- `id` (string, required)
- `url` (string, required): The page the store opened.
- `name` (string, required)
- `price` (number | null, required): The price the page shows first: the one of the colour in color.
- `coupon` (string | null, required): The promotion message of the product, in the store's words. Null when there is none.
- `images` (array, required): The gallery of the colour shown, main picture first.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first line of the page's shipping panel, with its condition.
- `ships_to` (string | null, required): Null: the page names no place.
- `condition` (string | null, required): Null: the store states none.
- `list_price` (number | null, required): The price struck through beside price. Null when there is none.
- `availability` (string | null, required): The store's sold-out words, else the delivery line.
- `review_count` (integer | null, required)
- `unread_parts` (array, required): The parts of the page this run could not read: shipping (delivery, delivery_options and availability), reviews (reviews; rating and review_count are then those of the store's own data). Empty when all were read.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `colors` (array, optional): The colours the page offers, each with its price.
- `reviews` (array | null, optional): The first reviews of the page, best rated first. Null when unread_parts holds reviews.
- `features` (array, optional)
- `variants` (array, optional): Each size of each colour the page offers.
- `attributes` (object, optional)
- `description` (string | null, optional)
- `size_ranges` (array, optional): The same product in the other size ranges, each a product of its own.
- `delivery_options` (array, optional): The options listed in the shipping panel. Empty when it lists none.

## FAQ

### What does "Get Columbia Canada product" do?

Read one product of Columbia Sportswear's Canadian store (columbiasportswear.ca, in English) from its link or its id: name, price and price before the discount for the colour shown, pictures, colours with their own prices, every size and colour with its stock, the Big, Tall or Plus versions, description, features, specifications, rating, review count and the first reviews. A link with ?color= opens that colour; without it, the store picks the colour, whose name is in color. price is the price of that colour: the others are in colors. delivery is the first line of the page's shipping panel, and delivery_options the options it lists. The store shows no delivery price and no place on a product. availability is the store's sold-out words when nothing can be ordered, else the delivery line; variants says which sizes can be ordered. unread_parts names a part of the page (shipping, reviews) that the run could not read. Prices are in Canadian dollars. A product that no longer exists is refused with an error.

### How do I automatically get Columbia Canada product on columbiasportswear.ca?

Ask an AI agent connected to Reduck to run reduck/columbiasportswear.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/columbiasportswear.ca/get-product

### Is there a columbiasportswear.ca API to get Columbia Canada product?

You do not need one. "Get Columbia Canada product" drives the real columbiasportswear.ca pages in a browser, so it works whether or not columbiasportswear.ca offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, badge, brand, color, price, colors, coupon, images, rating, reviews, currency, delivery, features, ships_to, variants, condition, attributes, list_price, description, size_ranges, availability, review_count, unread_parts, shipping_price, delivery_options.

### Do I need to be logged in to columbiasportswear.ca?

No. It only uses pages of columbiasportswear.ca that are reachable without signing in.

### Does it change anything on columbiasportswear.ca, or only read data?

It only reads. It looks things up on columbiasportswear.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/columbiasportswear.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/columbiasportswear.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/columbiasportswear.ca/get-product
