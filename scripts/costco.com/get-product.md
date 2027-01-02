# Get Costco product

Automatically get Costco product on costco.com. Get the details of one Costco product: price, availability, rating and description.

- Site: costco.com
- Address: `reduck/costco.com/get-product`
- Updated: 2026-12-28 (v12)
- Author: Reduck AI (reduck)

## About

Use it to check a Costco product before you buy or to follow its price. Give it the product's id or link. The price is the online price for a visitor who is not signed in, so it is empty on members-only items. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/costco.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/costco.com/get-product
```

## Input

- `product` (string, optional): The product id (the digits at the end of a costco.com/p/... link, e.g. 4000410259) or the product page link itself.
- `zipCode` (string, optional): A US ZIP code to deliver to (e.g. 10001), set as the page's How To Get It ZIP picker does: price, stock and delivery are then for it. Without it, the ZIP code Costco gives the browser; ships_to says which.
- `product_id` (string, optional): Older form of the same input: the product id only. Pass `product` instead.

## Output

- `url` (string, required)
- `name` (string, required)
- `product_id` (string, required)
- `brand` (string | null, optional)
- `price` (number | null, optional): The price the page shows, after an instant saving. Null on a members-only item, whose page asks to sign in for the price.
- `promo` (string | null, optional): The saving line under the price, already in the price, e.g. "Price includes $100 savings. Price valid through 1/6/27". Null without one.
- `coupon` (string | null, optional): What to do to pay less than price and what it saves, in the page's words, e.g. "Buy 2+ Costco Direct items; Instantly save an additional $100 - $400. See Product Details". Several are separated by " | ". Null when the page shows none.
- `images` (array, optional)
- `rating` (number | null, optional): Average rating as the page shows it, on a scale of 5.
- `currency` (string | null, optional)
- `delivery` (string | null, optional): The Delivery option of How To Get It, in the page's words, e.g. "Delivery Earliest Fri, Dec 18", or the delivery statement under the selected option, e.g. "2-Day Delivery: $3.00". Null when the page offers no delivery to the ZIP code or could not tell.
- `features` (array, optional)
- `ships_to` (string | null, optional): The ZIP code How To Get It names for its delivery and stock lines, e.g. "10001". Null when the page names none.
- `condition` (string | null, optional): Costco shows no condition on its products: always null.
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The was price the page shows beside an instant saving. Null without one.
- `description` (string | null, optional)
- `item_number` (string | null, optional): Costco item number (the page's Item #).
- `promo_terms` (string | null, optional): The line under the saving with its dates and limits, e.g. "While supplies last."
- `availability` (string | null, optional): schema.org availability as the page states it, e.g. InStock or OutOfStock.
- `members_only` (boolean, optional): The page shows Members Only with Sign In for Price instead of a price.
- `rating_count` (integer | null, optional): The count in the page's product data, which can lag behind review_count.
- `review_count` (integer | null, optional): The count shown beside the stars, e.g. (1770). Null when the page shows none.
- `shipping_price` (number | null, optional): The delivery fee that How To Get It states for the selected option, e.g. 3 for "2-Day Delivery: $3.00". Null when the page states no fee there.

## FAQ

### What does "Get Costco product" do?

Fetch one Costco.com product page from its product id (the number at the end of a costco.com/p/... link, e.g. 4000410259) or the link itself, for an optional US ZIP code (zipCode): name, brand, Costco item number, the online price in US dollars as the page shows it (after an instant saving) with the was price as list_price, the saving line and its terms, coupon (a further saving that asks something of the shopper, for example "Buy 2+ Costco Direct items; Instantly save an additional $100 - $400"), whether the item is members-only, availability, rating, review count, the delivery line of How To Get It (for example "Delivery Earliest Fri, Dec 18") and the shipping price when the page states one, the pictures of the gallery, description, feature bullets and breadcrumb. Prices are the signed-out price: null on members-only items, whose page asks to sign in for the price. Costco shows no item condition, so condition is always null. A link that is not a product page fails with an error. An id that does not exist fails with cause "not_found". When Costco refuses the browser, the run fails with cause "blocked".

### How do I automatically get Costco product on costco.com?

Ask an AI agent connected to Reduck to run reduck/costco.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com/get-product

### Is there a costco.com API to get Costco product?

You do not need one. "Get Costco product" drives the real costco.com pages in a browser, so it works whether or not costco.com offers an API for this.

### What information do I need to provide?

Optional: product, zipCode, product_id.

### What does it return?

It returns url, name, brand, price, promo, coupon, images, rating, currency, delivery, features, ships_to, condition, breadcrumb, list_price, product_id, description, item_number, promo_terms, availability, members_only, rating_count, review_count, shipping_price.

### Do I need to be logged in to costco.com?

No. It only uses pages of costco.com that are reachable without signing in.

### Does it change anything on costco.com, or only read data?

It only reads. It looks things up on costco.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/costco.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/costco.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/costco.com/get-product
