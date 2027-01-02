# Get Costco.ca product

Automatically get Costco.ca product on costco.ca. Fetch one Costco Canada (costco.ca) product page from its product id (the number at the end of a costco.ca/p/... link, e.g. 4000319022) or the link itself: name, brand, Costco item number, the price in Canadian dollars as the page shows it (after an instant saving) with the was price, the saving and its dates, whether the item is members-only, availability for the default postal code, the delivery line of How To Get It (for example Delivery Estimated Wed, Dec 23), its delivery note, rating, review count, the reviews the page carries, image, description, feature bullets and breadcrumb. Prices are the signed-out price: null on members-only items. Costco shows no item condition, so condition is always null. A link that is not a product page fails with an error; an id that does not exist fails with cause not_found.

- Site: costco.ca
- Address: `reduck/costco.ca/get-product`
- Updated: 2026-12-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.ca/get-product
```

## Input

- `product` (string, required): The product id (the digits at the end of a costco.ca/p/... link, e.g. 4000319022) or the product page link itself.
- `zipCode` (string, optional): A Canadian postal code to deliver to, e.g. V6B 1A1. Without it, the site's default place.

## Output

- `url` (string, required)
- `name` (string, required)
- `product_id` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows, after an instant saving. Null on a members-only item.
- `promo` (string | null, optional): The saving the page shows, e.g. $15 OFF.
- `coupon` (string | null, optional): What the shopper must do to pay less than the price. Costco applies its savings in the price: null unless the page shows one.
- `images` (array, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The delivery option of How To Get It, e.g. Delivery Estimated Wed, Dec 23.
- `features` (array, optional)
- `ships_to` (string | null, optional): The delivery postal code the page names, e.g. V6B 1A1.
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The was price beside an instant saving.
- `description` (string | null, optional)
- `item_number` (string | null, optional)
- `promo_dates` (string | null, optional): The dates of the saving, as the page writes them.
- `availability` (string | null, optional): The stock line for the delivery postal code, e.g. Available; else the stock state of the page's data.
- `members_only` (boolean, optional)
- `review_count` (integer | null, optional)
- `delivery_info` (string | null, optional): The note under the delivery options, e.g. Shipping & Handling Included.
- `shipping_price` (number | null, optional): The page gives no delivery price as a figure: always null; see delivery_info.

## FAQ

### What does "Get Costco.ca product" do?

Fetch one Costco Canada (costco.ca) product page from its product id (the number at the end of a costco.ca/p/... link, e.g. 4000319022) or the link itself: name, brand, Costco item number, the price in Canadian dollars as the page shows it (after an instant saving) with the was price, the saving and its dates, whether the item is members-only, availability for the default postal code, the delivery line of How To Get It (for example Delivery Estimated Wed, Dec 23), its delivery note, rating, review count, the reviews the page carries, image, description, feature bullets and breadcrumb. Prices are the signed-out price: null on members-only items. Costco shows no item condition, so condition is always null. A link that is not a product page fails with an error; an id that does not exist fails with cause not_found.

### How do I automatically get Costco.ca product on costco.ca?

Ask an AI agent connected to Reduck to run reduck/costco.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.ca/get-product

### Is there a costco.ca API to get Costco.ca product?

You do not need one. "Get Costco.ca product" drives the real costco.ca pages in a browser, so it works whether or not costco.ca offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, name, brand, price, promo, coupon, images, rating, reviews, currency, delivery, features, ships_to, condition, breadcrumb, list_price, product_id, description, item_number, promo_dates, availability, members_only, review_count, delivery_info, shipping_price.

### Do I need to be logged in to costco.ca?

No. It only uses pages of costco.ca that are reachable without signing in.

### Does it change anything on costco.ca, or only read data?

It only reads. It looks things up on costco.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.ca/get-product
