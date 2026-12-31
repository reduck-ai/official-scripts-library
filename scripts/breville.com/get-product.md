# Get Breville product

Automatically get Breville product on breville.com. Read one product page of breville.com, from its link or its product number (BES870), in its Australian store or, with country, in its New Zealand, US or Canadian one. Returns its name, model (sku), price and the struck-through price before a discount, stock, pictures, colours with the price and stock of each, star rating, review count and the first reviews, the offers included with the purchase, description and specifications. A link with a colour (?sku=) reads that colour. delivery is the store's delivery line, with its minimum order; availability is "Out of stock" when the page says so, that delivery line when the product can be ordered, and null when the store shows the product without selling it. A product the store does not have fails with an error that says so. The site asks for no postcode before the checkout.

- Site: breville.com
- Address: `reduck/breville.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/breville.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/breville.com/get-product
```

## Input

- `url` (string, required): The product's link, as Search Breville products gives it, or its product number, for example BES870.
- `country` (string, optional): The country to deliver to, which chooses the store and its currency: AU, NZ, US or CA. Default: the store of the link, else AU. The models of a colour differ between stores, so a link with ?sku= is for its own store.

## Output

- `sku` (string, required): The model number of the colour shown.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `colors` (array, required)
- `coupon` (string | null, required): Null: the page shows no coupon for the product. signup_offer holds what the store says of a discount on a first order.
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it, or when the ratings did not load.
- `reviews` (array | null, required): The first reviews of the page. Null when they did not load.
- `currency` (string | null, required)
- `delivery` (string | null, required): The store's delivery line, with its condition.
- `in_stock` (boolean | null, required): Whether the store has this colour in stock. Null when the store does not say.
- `ships_to` (string | null, required): The country of the store, as the page names it.
- `condition` (string | null, required): Null: the page states no condition.
- `list_price` (number | null, required): The price struck through beside price. Null when there is none.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `product_number` (string, required): The number all its colours share.
- `shipping_price` (number | null, required): Null: delivery is free from a minimum order, and the page shows no price below it.
- `color` (string | null, optional)
- `offer` (string | null, optional): The offer line under the price: extras that come with the purchase. It does not lower the price.
- `category` (string | null, optional)
- `description` (string | null, optional)
- `signup_offer` (string | null, optional): The store's text beside its mailing list form. In some stores it gives a discount on a first order for signing up; in others it holds the terms only.
- `specifications` (array, optional)
- `included_with_purchase` (array, optional)

## FAQ

### What does "Get Breville product" do?

Read one product page of breville.com, from its link or its product number (BES870), in its Australian store or, with country, in its New Zealand, US or Canadian one. Returns its name, model (sku), price and the struck-through price before a discount, stock, pictures, colours with the price and stock of each, star rating, review count and the first reviews, the offers included with the purchase, description and specifications. A link with a colour (?sku=) reads that colour. delivery is the store's delivery line, with its minimum order; availability is "Out of stock" when the page says so, that delivery line when the product can be ordered, and null when the store shows the product without selling it. A product the store does not have fails with an error that says so. The site asks for no postcode before the checkout.

### How do I automatically get Breville product on breville.com?

Ask an AI agent connected to Reduck to run reduck/breville.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breville.com/get-product

### Is there a breville.com API to get Breville product?

You do not need one. "Get Breville product" drives the real breville.com pages in a browser, so it works whether or not breville.com offers an API for this.

### What information do I need to provide?

Required: url. Optional: country.

### What does it return?

It returns sku, url, name, color, offer, price, colors, coupon, images, rating, reviews, category, currency, delivery, in_stock, ships_to, condition, list_price, description, availability, review_count, signup_offer, product_number, shipping_price, specifications, included_with_purchase.

### Do I need to be logged in to breville.com?

No. It only uses pages of breville.com that are reachable without signing in.

### Does it change anything on breville.com, or only read data?

It only reads. It looks things up on breville.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/breville.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/breville.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/breville.com/get-product
