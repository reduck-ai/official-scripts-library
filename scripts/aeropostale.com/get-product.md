# Get Aéropostale product

Automatically get Aéropostale product on aeropostale.com. Read one Aéropostale product (aeropostale.com, US clothing store) from its link or its style number: name, price in US dollars, the price before a discount, the promotion of the page with its terms, badges, pictures, rating, review count and the reviews the page shows, description, category path, and every color and size with whether it can be bought and a link that opens it. The link of a color or a size gives that one: its price, pictures and stock line. coupon is a promotion that the price does not include, such as "Buy 1, Get 1 Free Jeans". list_price is mostly the shop's "Comp. Value": the price it asked before, or its estimate of what other shops ask; list_price_text gives its words. delivery is the first shipping method the page lists, with its time and cost, and shipping_methods gives them all; free_shipping_offer is the shop's banner, such as free shipping over $50. zipCode chooses the Aéropostale store nearest to a US ZIP code: ships_to names it, and pickup gives its stock of the selected size. Without it, ships_to is the store the site picks. Shipping costs are the same for the whole country. A product the shop no longer sells fails with an error.

- Site: aeropostale.com
- Address: `reduck/aeropostale.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/aeropostale.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/aeropostale.com/get-product
```

## Input

- `id` (string, optional): The style number, e.g. 81995997, or the number of one size (sku). Give url or id.
- `url` (string, optional): The product's page on aeropostale.com, e.g. from Search Aéropostale products, or the link of a color or a size from an earlier answer. Give url or id.
- `zipCode` (string, optional): A US ZIP code: chooses the Aéropostale store nearest to it, within 300 miles, for pickup.

## Output

- `id` (string, required)
- `sku` (string | null, required): The number of the selected size and color. Null while no size is selected.
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `colors` (array, required)
- `coupon` (string | null, required): What the shopper must do to pay less than price, as written. Null when the page shows none.
- `images` (array, required)
- `pickup` (object | null, required): Pickup in the store nearest to zipCode. Null without zipCode, or when no store is within 300 miles.
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `reviews` (array, required): The written reviews the page shows first, up to 8. review_count also counts ratings without text.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): The store chosen for zipCode, else the store the page names for pickup. Null when there is none.
- `condition` (string | null, required): Null: the site states none (new items only).
- `list_price` (number | null, required): The higher price beside price. Null when the page shows none, or one equal to price.
- `availability` (string | null, required): The online stock line of the selected size, else (no size selected yet) the first shipping line. sizes says which ones can be bought.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The cost of the first shipping method the page lists. free_shipping_offer can make it free.
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `badges` (array, optional)
- `details` (array, optional)
- `promotion` (string | null, optional)
- `breadcrumb` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `list_price_text` (string | null, optional): As written, e.g. "Comp. Value: $64.95".
- `promotion_terms` (string | null, optional)
- `shipping_methods` (array, optional)
- `free_shipping_offer` (string | null, optional): The banner at the top of the page about free shipping, as written, with its condition.

## FAQ

### What does "Get Aéropostale product" do?

Read one Aéropostale product (aeropostale.com, US clothing store) from its link or its style number: name, price in US dollars, the price before a discount, the promotion of the page with its terms, badges, pictures, rating, review count and the reviews the page shows, description, category path, and every color and size with whether it can be bought and a link that opens it. The link of a color or a size gives that one: its price, pictures and stock line. coupon is a promotion that the price does not include, such as "Buy 1, Get 1 Free Jeans". list_price is mostly the shop's "Comp. Value": the price it asked before, or its estimate of what other shops ask; list_price_text gives its words. delivery is the first shipping method the page lists, with its time and cost, and shipping_methods gives them all; free_shipping_offer is the shop's banner, such as free shipping over $50. zipCode chooses the Aéropostale store nearest to a US ZIP code: ships_to names it, and pickup gives its stock of the selected size. Without it, ships_to is the store the site picks. Shipping costs are the same for the whole country. A product the shop no longer sells fails with an error.

### How do I automatically get Aéropostale product on aeropostale.com?

Ask an AI agent connected to Reduck to run reduck/aeropostale.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aeropostale.com/get-product

### Is there a aeropostale.com API to get Aéropostale product?

You do not need one. "Get Aéropostale product" drives the real aeropostale.com pages in a browser, so it works whether or not aeropostale.com offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, sku, url, name, size, brand, color, price, sizes, badges, colors, coupon, images, pickup, rating, details, reviews, currency, delivery, ships_to, condition, promotion, breadcrumb, list_price, price_text, description, availability, review_count, shipping_price, list_price_text, promotion_terms, shipping_methods, free_shipping_offer.

### Do I need to be logged in to aeropostale.com?

No. It only uses pages of aeropostale.com that are reachable without signing in.

### Does it change anything on aeropostale.com, or only read data?

It only reads. It looks things up on aeropostale.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/aeropostale.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/aeropostale.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/aeropostale.com/get-product
