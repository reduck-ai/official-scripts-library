# Get Besson product

Automatically get Besson product on besson-shoes.com. Read one product of Besson (besson-shoes.com) from its URL or its reference: name, brand, price, price before a discount, pictures, stock line, sizes with their stock, colours, delivery options with their prices, description, materials, rating with its breakdown, and all its customer reviews, in the shop's order (best rated first). member_price is the lower price kept for members of the loyalty programme, and member_offer the conditions the page gives for it; price is what everyone else pays. delivery is the first option that is not a pickup in a Besson store, and shipping_price its price, which the shop gives as a starting price. country opens the product in the store of a country Besson delivers to. A product the shop no longer has is refused with the cause not_found.

- Site: besson-shoes.com
- Address: `reduck/besson-shoes.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/besson-shoes.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/besson-shoes.com/get-product
```

## Input

- `sku` (string, optional): The reference of the product, as Search Besson products gives it: the digits at the end of its URL.
- `url` (string, optional): The URL of the product page, as Search Besson products gives it. Give this or sku.
- `country` (string, optional): The country to deliver to, as a code: FR, MC, BE, ES, DE, IT, LU, NL or PT. Default: the store of the URL, or France.

## Output

- `sku` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price without the loyalty programme.
- `coupon` (string | null, required): What to do to pay less than price, in the page's words: the price for members of the loyalty programme and its conditions. Null when the page shows none.
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: the page names no delivery place.
- `condition` (string | null, required): Null: the shop states no condition.
- `list_price` (number | null, required): The price before a discount. Null when the page shows none.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): The price in delivery, for one or two products.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `reviews` (array, optional)
- `attributes` (array, optional)
- `breadcrumb` (array, optional)
- `fit_advice` (string | null, optional)
- `description` (string | null, optional)
- `badge_images` (array, optional): The badges drawn on the picture, which the shop shows as pictures.
- `member_offer` (string | null, optional): The condition of the member price, as the page writes it.
- `member_price` (number | null, optional): The price for members of the loyalty programme. Null when the page shows none.
- `announcements` (array, optional): The messages of the bar at the top of the page, for the whole shop. One can give a discount code and what it applies to.
- `rating_criteria` (array, optional)
- `delivery_options` (array, optional): Every delivery and pickup line of the page.
- `rating_breakdown` (object | null, optional): The number of reviews for each number of stars.

## FAQ

### What does "Get Besson product" do?

Read one product of Besson (besson-shoes.com) from its URL or its reference: name, brand, price, price before a discount, pictures, stock line, sizes with their stock, colours, delivery options with their prices, description, materials, rating with its breakdown, and all its customer reviews, in the shop's order (best rated first). member_price is the lower price kept for members of the loyalty programme, and member_offer the conditions the page gives for it; price is what everyone else pays. delivery is the first option that is not a pickup in a Besson store, and shipping_price its price, which the shop gives as a starting price. country opens the product in the store of a country Besson delivers to. A product the shop no longer has is refused with the cause not_found.

### How do I automatically get Besson product on besson-shoes.com?

Ask an AI agent connected to Reduck to run reduck/besson-shoes.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/besson-shoes.com/get-product

### Is there a besson-shoes.com API to get Besson product?

You do not need one. "Get Besson product" drives the real besson-shoes.com pages in a browser, so it works whether or not besson-shoes.com offers an API for this.

### What information do I need to provide?

Optional: sku, url, country.

### What does it return?

It returns sku, url, name, brand, color, price, sizes, colors, coupon, images, rating, reviews, currency, delivery, ships_to, condition, attributes, breadcrumb, fit_advice, list_price, description, availability, badge_images, member_offer, member_price, review_count, announcements, shipping_price, rating_criteria, delivery_options, rating_breakdown.

### Do I need to be logged in to besson-shoes.com?

No. It only uses pages of besson-shoes.com that are reachable without signing in.

### Does it change anything on besson-shoes.com, or only read data?

It only reads. It looks things up on besson-shoes.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/besson-shoes.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/besson-shoes.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/besson-shoes.com/get-product
