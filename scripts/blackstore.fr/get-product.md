# Get Blackstore France product

Automatically get Blackstore France product on blackstore.fr. Read one product of Blackstore (blackstore.fr, French fashion and sneakers shop) from its link or its id, as Search Blackstore France products returns them. Returns its name, brand, price in euros, the struck-through price when everyone gets a reduction, badges, pictures, every size with its stock and price, the other colours (each a product of its own), description, composition, care and category path. Many reductions are for members of the shop's free loyalty programme only: price is then what everyone else pays, member_price the reduced price, and coupon gives the offer and its condition in the shop's words. The page gives its delivery and pickup lines for one size: size chooses it, else the first size in stock is read, and selected_size says which. availability is the first of these lines that can be had, or the shop's sold-out line. A product that is sold out online keeps its page but shows no price. The page shows no delivery price, only offers for members in shop_offers, so shipping_price is null. The shop shows no ratings, reviews or condition, and takes no delivery postcode or country. An id that the shop does not have, and a size that the product does not have, are refused. Texts are in French.

- Site: blackstore.fr
- Address: `reduck/blackstore.fr/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/blackstore.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/blackstore.fr/get-product
```

## Input

- `id` (string, optional): The id of a product (the id of a search or deals item), for example "V50002 NRY". Give url or id.
- `url` (string, optional): The link of a product page (the url of a search or deals item). Give url or id.
- `size` (string, optional): A size as sizes gives it, for example 32/32 or 38: delivery, pickup and availability are then those of this size.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `price` (number | null, required): The price that everyone pays, in currency. Null when the page shows none, as for a product sold out online.
- `sizes` (array | null, required): Every size, with its stock and prices. Empty when the product is sold out online; null when this run could not read them.
- `coupon` (string | null, required): The offer for members of the free loyalty programme, with its condition when the page gives it, in the page's words. price does not include it. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required): Null: the shop shows no product ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line for the selected size, for example Livraison en 48H.
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): Null: the shop states no condition.
- `read_from` (string, required): product_page, or search when the shop did not let this browser open the page: availability, delivery, pickup, shop_offers, color, colors, attributes, sections and breadcrumb are then null, as only the page gives them, and images can be fewer.
- `list_price` (number | null, required): The struck-through price. Null when the page strikes none, as for a member price.
- `availability` (string | null, required): The first delivery or pickup line that can be had for the selected size, else the sold-out line of the page.
- `review_count` (integer | null, required): Null: the shop shows no product reviews.
- `selected_size` (string | null, required): The size that availability, delivery and pickup are for. Null when none is in stock.
- `shipping_price` (number | null, required): Null: the page shows no delivery price.
- `color` (string | null, optional): The colour of this product. Null when the page has no colour list.
- `badges` (array, optional)
- `colors` (array | null, optional): The colours of the model, each a product of its own.
- `pickup` (string | null, optional): The store pickup line for the selected size.
- `sections` (array | null, optional): The description and care sections of the page.
- `attributes` (object | null, optional)
- `breadcrumb` (array | null, optional)
- `price_from` (boolean, optional): True when the page says that the price is the lowest one (À partir de).
- `price_text` (string | null, optional)
- `size_label` (string | null, optional)
- `shop_offers` (array | null, optional): The delivery, return and pickup offers of the shop that the page shows under the button.
- `colors_label` (string | null, optional): The number of colours, as a search writes it. Null when colors lists them.
- `member_price` (number | null, optional): The price for members of the shop's free loyalty programme. Null when the page shows none.
- `discount_label` (string | null, optional)
- `member_price_label` (string | null, optional)

## FAQ

### What does "Get Blackstore France product" do?

Read one product of Blackstore (blackstore.fr, French fashion and sneakers shop) from its link or its id, as Search Blackstore France products returns them. Returns its name, brand, price in euros, the struck-through price when everyone gets a reduction, badges, pictures, every size with its stock and price, the other colours (each a product of its own), description, composition, care and category path. Many reductions are for members of the shop's free loyalty programme only: price is then what everyone else pays, member_price the reduced price, and coupon gives the offer and its condition in the shop's words. The page gives its delivery and pickup lines for one size: size chooses it, else the first size in stock is read, and selected_size says which. availability is the first of these lines that can be had, or the shop's sold-out line. A product that is sold out online keeps its page but shows no price. The page shows no delivery price, only offers for members in shop_offers, so shipping_price is null. The shop shows no ratings, reviews or condition, and takes no delivery postcode or country. An id that the shop does not have, and a size that the product does not have, are refused. Texts are in French.

### How do I automatically get Blackstore France product on blackstore.fr?

Ask an AI agent connected to Reduck to run reduck/blackstore.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackstore.fr/get-product

### Is there a blackstore.fr API to get Blackstore France product?

You do not need one. "Get Blackstore France product" drives the real blackstore.fr pages in a browser, so it works whether or not blackstore.fr offers an API for this.

### What information do I need to provide?

Optional: id, url, size.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, coupon, images, pickup, rating, currency, delivery, sections, ships_to, condition, read_from, attributes, breadcrumb, list_price, price_from, price_text, size_label, shop_offers, availability, colors_label, member_price, review_count, selected_size, discount_label, shipping_price, member_price_label.

### Do I need to be logged in to blackstore.fr?

No. It only uses pages of blackstore.fr that are reachable without signing in.

### Does it change anything on blackstore.fr, or only read data?

It only reads. It looks things up on blackstore.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/blackstore.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/blackstore.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/blackstore.fr/get-product
