# Get Cotton On product

Automatically get Cotton On product on cottonon.com. Read one Cotton On product (cottonon.com) from its URL or its id (style and colour, as Search Cotton On products returns it): name, brand, price, price before discount and the saving shown, coupon, promotion line with its terms, pictures of the gallery, rating and review count, colour shown and the other colours, each size with whether it can be bought online, stock line and delivery line. coupon is what the shopper must do to pay less than price: buy several, or type the code the page gives for sale items; it is null when the promotion is already in price. country picks the store of one of the nine countries the site delivers to on this address (US by default, AU, NZ, HK, MY, SG, GB, ZA, BR), with its own price and stock. zipCode adds the five stores nearest a postcode with their stock of one size (size, else the first sold online); the site refuses this store search to some browsers, and stores is then null while the product is complete. ships_to is the place the page names: the postcode once its stores were found, else the country. A product the store no longer sells fails with an error.

- Site: cottonon.com
- Address: `reduck/cottonon.com/get-product`
- Updated: 2026-12-27 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cottonon.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cottonon.com/get-product
```

## Input

- `id` (string, optional): The product's id, e.g. 2060787-19 (from Search Cotton On products). Give url or id.
- `url` (string, optional): The product's page on cottonon.com, e.g. https://cottonon.com/US/low-rise-wide-jean/2060787-19.html. Its store is read unless country names another.
- `size` (string, optional): With zipCode: the size to look for in stores, as sizes names it. Default: the first size that can be bought online.
- `country` (string, optional): The country to deliver to, among those of the site's country picker: its store's price, stock and delivery are returned. Default: the store of url, else US.
- `zipCode` (string, optional): A postcode of the country: returns in stores the stock of the stores near it, for one size. Delivery and price are the same in the whole country. The stores of GB and BR take no postcode: stores is then null.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay without the coupon.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the page's words: buy several ("2 FOR $25"), or, on a reduced item, type the code that the page's banner gives for sale items ("take an extra 20% off sale with code: extra20 Online exclusive. T&Cs apply."). Null when the page shows none, or when the promotion is already in price.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `stores` (array | null, required): The stores near zipCode, nearest first, with their stock of stores_size. Empty when the site finds none. Null without zipCode, in a country whose store takes no postcode, or when the site did not answer.
- `currency` (string | null, required)
- `delivery` (string | null, required): The delivery line under the add-to-bag button, as written.
- `ships_to` (string | null, required): The place the page names: the postcode in its location box once stores near it were found, else the country of its header (United States). The delivery line is the same in the whole country.
- `condition` (string | null, required): Null: the page states no condition (new items only).
- `availability` (string | null, required): The online stock line when the page shows one (a product with one size), else the delivery line when at least one size can be bought online; null when every size is sold out online.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: delivery is free only from a minimum order (Free delivery on orders $75+), and the page gives no other price.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `saving` (string | null, optional): The saving the page shows beside the price, as written (for example -44%).
- `promotion` (string | null, optional): The promotion lines beside the price, as written, also when price already includes them.
- `list_price` (number | null, optional)
- `stores_size` (string | null, optional)
- `sign_up_offer` (string | null, optional): The offer the page makes to a shopper who subscribes, as written ("Join for 20% Off"). The page does not say whether it covers this product. Null when it shows none.
- `promotion_terms` (string | null, optional): The terms of the promotion, as written: what it covers, and what it cannot be combined with. Null when the page gives none.

## FAQ

### What does "Get Cotton On product" do?

Read one Cotton On product (cottonon.com) from its URL or its id (style and colour, as Search Cotton On products returns it): name, brand, price, price before discount and the saving shown, coupon, promotion line with its terms, pictures of the gallery, rating and review count, colour shown and the other colours, each size with whether it can be bought online, stock line and delivery line. coupon is what the shopper must do to pay less than price: buy several, or type the code the page gives for sale items; it is null when the promotion is already in price. country picks the store of one of the nine countries the site delivers to on this address (US by default, AU, NZ, HK, MY, SG, GB, ZA, BR), with its own price and stock. zipCode adds the five stores nearest a postcode with their stock of one size (size, else the first sold online); the site refuses this store search to some browsers, and stores is then null while the product is complete. ships_to is the place the page names: the postcode once its stores were found, else the country. A product the store no longer sells fails with an error.

### How do I automatically get Cotton On product on cottonon.com?

Ask an AI agent connected to Reduck to run reduck/cottonon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cottonon.com/get-product

### Is there a cottonon.com API to get Cotton On product?

You do not need one. "Get Cotton On product" drives the real cottonon.com pages in a browser, so it works whether or not cottonon.com offers an API for this.

### What information do I need to provide?

Optional: id, url, size, country, zipCode.

### What does it return?

It returns id, url, name, brand, color, price, sizes, colors, coupon, images, rating, saving, stores, currency, delivery, ships_to, condition, promotion, list_price, stores_size, availability, review_count, sign_up_offer, shipping_price, promotion_terms.

### Do I need to be logged in to cottonon.com?

No. It only uses pages of cottonon.com that are reachable without signing in.

### Does it change anything on cottonon.com, or only read data?

It only reads. It looks things up on cottonon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cottonon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cottonon.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cottonon.com/get-product
