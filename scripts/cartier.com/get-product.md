# Get Cartier product

Automatically get Cartier product on cartier.com. Read one Cartier product from its link or its reference, in the store of a country: name, description, price and currency, pictures, stock line, delivery line, services, sizes with the stock of each, the same product in other materials, badges and breadcrumb. With country, a link of one store opens the same product in the store of another country, by its reference. A product sold in several sizes at different prices gives its lowest price in price and its highest in price_max. Price is null for products whose price is on request. Cartier shows no ratings and no reviews. A product that the store does not have is refused, and so is a link that Cartier sends to another product. The stores outside the US and Canada show no delivery line on the page: delivery and shipping_price are then null.

- Site: cartier.com
- Address: `reduck/cartier.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cartier.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cartier.com/get-product
```

## Input

- `id` (string, optional): Cartier reference of the product, for example B6067517. Used when url is not given.
- `url` (string, optional): Link of the product page on cartier.com, as search-products returns it. Its country is the one of the link unless country is given.
- `country` (string, optional): Country to deliver to, as a code: it opens the Cartier store of that country, with its prices and currency. Any country of the site's picker that has its store on cartier.com (US, CA, GB, FR, DE, IT, ES, CH, JP, AE, AU...). Pages are in English, except JP and RU. Default: the country of the link, else US.

## Output

- `id` (string, required): Cartier's reference of the product read. The same product is B6067517 in the US and Canada and CRB6067517 in the other stores.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): Price in currency. For a product sold in several sizes at different prices, the lowest one, which the page shows first. Null when the page shows no price (price on request).
- `badges` (array, required): Labels such as NEW or TRY ON.
- `coupon` (string | null, required): What to do to pay less than price. Null: Cartier shows none.
- `images` (array, required): Pictures, main one first, at the size the page draws. Empty when it shows none.
- `rating` (number | null, required): Null: Cartier shows no ratings.
- `options` (array, required): What the page lets the shopper choose, such as the size. Empty when there is nothing to choose.
- `currency` (string | null, required): Code of the currency of price. Null when price is null.
- `delivery` (string | null, required): The delivery line of the page ("Complimentary shipping"). Null when the page shows none.
- `services` (array, required): The service lines of the page: its shipping and its returns. Empty when it shows none.
- `ships_to` (string | null, required): The country the page names for its store ("United States"). Each store delivers in its own country only.
- `condition` (string | null, required): Null: Cartier states none.
- `price_max` (number | null, required): The upper end of the range when the price depends on the size ("$131 - $180"). Null when there is one price.
- `tax_label` (string | null, required): What the page says of taxes beside the price ("incl. VAT"). Null when it says nothing.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): Price before a discount, struck through beside price. Null when none is.
- `price_text` (string | null, required): The price as written.
- `variations` (array, required): The same product in other materials or models, each a product of its own.
- `description` (string | null, required): The description of the page.
- `availability` (string | null, required): The stock line of the page ("Unavailable online"), else its delivery line. The stock of each size is in options. Null when the page shows neither.
- `review_count` (integer | null, required): Null: Cartier shows no reviews.
- `shipping_price` (number | null, required): What delivery adds to price. 0 when the page says shipping is complimentary. Null when the page shows no price or no delivery line.

## FAQ

### What does "Get Cartier product" do?

Read one Cartier product from its link or its reference, in the store of a country: name, description, price and currency, pictures, stock line, delivery line, services, sizes with the stock of each, the same product in other materials, badges and breadcrumb. With country, a link of one store opens the same product in the store of another country, by its reference. A product sold in several sizes at different prices gives its lowest price in price and its highest in price_max. Price is null for products whose price is on request. Cartier shows no ratings and no reviews. A product that the store does not have is refused, and so is a link that Cartier sends to another product. The stores outside the US and Canada show no delivery line on the page: delivery and shipping_price are then null.

### How do I automatically get Cartier product on cartier.com?

Ask an AI agent connected to Reduck to run reduck/cartier.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cartier.com/get-product

### Is there a cartier.com API to get Cartier product?

You do not need one. "Get Cartier product" drives the real cartier.com pages in a browser, so it works whether or not cartier.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, price, badges, coupon, images, rating, options, currency, delivery, services, ships_to, condition, price_max, tax_label, breadcrumb, list_price, price_text, variations, description, availability, review_count, shipping_price.

### Do I need to be logged in to cartier.com?

No. It only uses pages of cartier.com that are reachable without signing in.

### Does it change anything on cartier.com, or only read data?

It only reads. It looks things up on cartier.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cartier.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cartier.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cartier.com/get-product
