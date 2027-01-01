# Get Albertsons product

Automatically get Albertsons product on albertsons.com. Read one product of Albertsons.com from its link or its id, at the store that serves a US ZIP code: name, price in US dollars, list_price (the crossed-out price before a discount), coupon (a coupon to clip, or an offer on several items), promotion with its end date, unit price, size, pictures, availability, rating, review count, categories, dietary tags, description, ingredients and the other sections of its page. availability is "Out of stock", else the page's delivery or pickup line; ships_to is the place as the site names it. A product that the store does not sell has sold_at_store false and no price. For a product that the site's default store does not carry, the site draws no description, ingredients or categories: they are empty, and the rest is given. price_note is "approx" for a product sold by weight. Give the ZIP code of the search that found the product. An unknown product is refused, and so is a ZIP code that only sister stores (Safeway, Vons…) serve.

- Site: albertsons.com
- Address: `reduck/albertsons.com/get-product`
- Updated: 2026-12-31 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/albertsons.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/albertsons.com/get-product
```

## Input

- `product` (string, required): The product's link on albertsons.com, or its id, e.g. "119010256" (id or url of Search Albertsons products).
- `zipCode` (string, optional): US ZIP code to deliver to, e.g. "89123": price, stock and coupons are those of the Albertsons store that serves it. Default 83713 (Boise, Idaho), the site's own.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price at the store, for one item. For a product sold by weight, an estimate for one piece (see price_note and unit_price_text). Null when the store does not sell it.
- `coupon` (string | null, required): What to do to pay less than price: a coupon to clip with a signed-in account ("Clip coupon for $9.99 each (22.6-25.9-oz. Limit 4.)") or an offer on several items ("Add 2 Total For Offer"). Several are separated by " | ". Null when there is none.
- `images` (array, required)
- `rating` (number | null, required): Average rating out of 5. Null when no one rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): "Delivery available" when the store delivers it. Null otherwise.
- `ships_to` (string, required): The place in the site's header: "Delivery to 89123", or a store's address where it only sells in store.
- `condition` (string | null, required): Null: Albertsons shows no condition.
- `list_price` (number | null, required): The price before the discount, crossed out beside price. Null when none is crossed out.
- `availability` (string | null, required): "Out of stock", else the first line of the page's Shopping Options that the store offers: "Delivery available" or "Pickup available". Null when the store does not sell it.
- `review_count` (integer | null, required)
- `sold_at_store` (boolean, required): False when the store of the ZIP code does not sell the product.
- `shipping_price` (number | null, required): Null: Albertsons shows no delivery price on its products.
- `upc` (string | null, optional)
- `more` (string | null, optional): The page's More section: directions, warnings, producer.
- `size` (string | null, optional)
- `shelf` (string | null, optional)
- `badges` (array, optional)
- `labels` (array, optional)
- `store_id` (string, optional)
- `promotion` (string | null, optional): The sale in the site's words, e.g. "On Sale Now: $6.99 Save Up To: $3.0".
- `categories` (array, optional)
- `department` (string | null, optional)
- `price_note` (string | null, optional): "approx" when the price is an estimate for a product sold by weight.
- `description` (string | null, optional)
- `ingredients` (string | null, optional)
- `dietary_tags` (array, optional)
- `aisle_location` (string | null, optional)
- `promotion_ends` (string | null, optional)
- `unit_price_text` (string | null, optional)

## FAQ

### What does "Get Albertsons product" do?

Read one product of Albertsons.com from its link or its id, at the store that serves a US ZIP code: name, price in US dollars, list_price (the crossed-out price before a discount), coupon (a coupon to clip, or an offer on several items), promotion with its end date, unit price, size, pictures, availability, rating, review count, categories, dietary tags, description, ingredients and the other sections of its page. availability is "Out of stock", else the page's delivery or pickup line; ships_to is the place as the site names it. A product that the store does not sell has sold_at_store false and no price. For a product that the site's default store does not carry, the site draws no description, ingredients or categories: they are empty, and the rest is given. price_note is "approx" for a product sold by weight. Give the ZIP code of the search that found the product. An unknown product is refused, and so is a ZIP code that only sister stores (Safeway, Vons…) serve.

### How do I automatically get Albertsons product on albertsons.com?

Ask an AI agent connected to Reduck to run reduck/albertsons.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/albertsons.com/get-product

### Is there a albertsons.com API to get Albertsons product?

You do not need one. "Get Albertsons product" drives the real albertsons.com pages in a browser, so it works whether or not albertsons.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns id, upc, url, more, name, size, price, shelf, badges, coupon, images, labels, rating, currency, delivery, ships_to, store_id, condition, promotion, categories, department, list_price, price_note, description, ingredients, availability, dietary_tags, review_count, sold_at_store, aisle_location, promotion_ends, shipping_price, unit_price_text.

### Do I need to be logged in to albertsons.com?

No. It only uses pages of albertsons.com that are reachable without signing in.

### Does it change anything on albertsons.com, or only read data?

It only reads. It looks things up on albertsons.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/albertsons.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/albertsons.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/albertsons.com/get-product
