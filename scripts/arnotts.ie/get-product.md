# Get Arnotts product

Automatically get Arnotts product on arnotts.ie. Fetch one product page of Arnotts (arnotts.ie), the Dublin department store, by its link or its product number. Returns name, brand, price and price before the reduction, recommended price, currency, pictures, badges, special offers, the coupon (an offer that lowers the price further, such as an extra 15% off at checkout), stock or delivery line, delivery price, color, sizes with their stock, every variant with its own number and price, category path, the text of each section (description, details, delivery and returns), the rating, the review count and the first five reviews. country picks the store: IE (Ireland, in euros, the default) or GB (Northern Ireland, in pounds); no other country is served. The price is null where the page shows none. When the price depends on the size, price is the lowest one shown and price_max the highest. An unknown product, or a link that opens another product, fails with an error that says so.

- Site: arnotts.ie
- Address: `reduck/arnotts.ie/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/arnotts.ie/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/arnotts.ie/get-product
```

## Input

- `product` (string, required): The link of a product page of arnotts.ie (the url of Search Arnotts products), or its product number (the number at the end of that link, for example 196864889).
- `country` (string, optional): Where to deliver, as the site's delivery location picker offers it: IE (Ireland, in euros) or GB (Northern Ireland, in pounds). Default: the store of the link, else IE.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price to pay. The lowest one when the price depends on the size and none is chosen. Null when the page shows no price.
- `coupon` (string | null, required): Each special offer that lowers the price further than price, as its title and its text on the page ("Enjoy Extra 15% Off Phase Eight: ... Discount applied at Checkout."), separated by " | ". Null when the page shows none: the sale's offers are already in price, and a free gift with a spend is in offers only.
- `images` (array, required): The gallery, main picture first.
- `rating` (number | null, required): Average rating out of 5. Null when no one rated the product.
- `currency` (string | null, required): EUR or GBP. Null when price is null.
- `delivery` (string | null, required): The first delivery option the page lists, with its cost. The Delivery & Returns section lists the others, among them the price for furniture and large items.
- `ships_to` (string | null, required): The delivery location the page names: "IE (€)" for Ireland, "NI (£)" for Northern Ireland.
- `condition` (string | null, required): Null: the shop's pages state no condition.
- `product_id` (string, required): The number of the product or variant the page shows.
- `availability` (string | null, required): The stock line ("Out of stock", "Low Stock"), else the first delivery line. sizes and variants give the stock of each.
- `requested_id` (string, required): The product number asked for.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The cost of the option in delivery. Null when the page shows no product price.
- `rrp` (number | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `badges` (array, optional): The labels on the product, for example "SALE".
- `offers` (array, optional): The titles of the special offers of the product.
- `reviews` (array, optional): The first five reviews, as the page lists them.
- `sections` (array, optional): The text sections of the page: description, details, delivery and returns, ingredients.
- `variants` (array, optional): Each size or color of the product, with its own number. Empty when there is one version.
- `master_id` (string | null, optional): The number shared by every variant of the product.
- `price_max` (number | null, optional): The highest price of a range. Null when the page shows one price.
- `breadcrumb` (array, optional)
- `collection` (string | null, optional): The line between the brand and the name: a collection, or the maker's model number.
- `list_price` (number | null, optional): The struck-through price. Null when the product is not reduced.
- `price_note` (string | null, optional): The line under the price, for example "Lowest Price in 30 Days".
- `price_text` (string | null, optional)
- `rating_breakdown` (object | null, optional): The number of reviews for each number of stars.

## FAQ

### What does "Get Arnotts product" do?

Fetch one product page of Arnotts (arnotts.ie), the Dublin department store, by its link or its product number. Returns name, brand, price and price before the reduction, recommended price, currency, pictures, badges, special offers, the coupon (an offer that lowers the price further, such as an extra 15% off at checkout), stock or delivery line, delivery price, color, sizes with their stock, every variant with its own number and price, category path, the text of each section (description, details, delivery and returns), the rating, the review count and the first five reviews. country picks the store: IE (Ireland, in euros, the default) or GB (Northern Ireland, in pounds); no other country is served. The price is null where the page shows none. When the price depends on the size, price is the lowest one shown and price_max the highest. An unknown product, or a link that opens another product, fails with an error that says so.

### How do I automatically get Arnotts product on arnotts.ie?

Ask an AI agent connected to Reduck to run reduck/arnotts.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arnotts.ie/get-product

### Is there a arnotts.ie API to get Arnotts product?

You do not need one. "Get Arnotts product" drives the real arnotts.ie pages in a browser, so it works whether or not arnotts.ie offers an API for this.

### What information do I need to provide?

Required: product. Optional: country.

### What does it return?

It returns rrp, url, name, brand, color, price, sizes, badges, coupon, images, offers, rating, reviews, currency, delivery, sections, ships_to, variants, condition, master_id, price_max, breadcrumb, collection, list_price, price_note, price_text, product_id, availability, requested_id, review_count, shipping_price, rating_breakdown.

### Do I need to be logged in to arnotts.ie?

No. It only uses pages of arnotts.ie that are reachable without signing in.

### Does it change anything on arnotts.ie, or only read data?

It only reads. It looks things up on arnotts.ie and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/arnotts.ie/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/arnotts.ie/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/arnotts.ie/get-product
