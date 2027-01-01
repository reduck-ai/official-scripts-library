# Get City Beach product

Automatically get City Beach product on citybeach.com. Read one product of City Beach (citybeach.com, the Australian surf, skate and fashion shop) from its link or its product number, as Search City Beach products and List City Beach deals return them: name, brand, price, the struck-through price, the coupon (a multi-buy offer), every promotion label, badges, pictures, rating with its breakdown, review count and the latest 8 reviews, the colours with their own product numbers, the sizes with their stock, details, size and fit, delivery and returns, and the rewards offer. availability says "Out Of Stock" on a sold-out product, else which delivery is available. For Australia, delivery_options are the lines of the page's Delivery options panel for a postcode (4000, Brisbane, when none is given); delivery and shipping_price are the first available one. country sets another of the shop's shipping countries: the price is then that of its store, in its currency, and the delivery is the line of its shipping table when the page has one; shipping_price is null when the cost depends on a condition. ships_to names the place. A product the shop does not have, or does not sell in that country, fails with cause not_found.

- Site: citybeach.com
- Address: `reduck/citybeach.com/get-product`
- Updated: 2027-01-01 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/citybeach.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/citybeach.com/get-product
```

## Input

- `id` (string, optional): The product number, for example 20410702-03. Give url or id.
- `url` (string, optional): The link of the product page, for example https://www.citybeach.com/au/billabong-throw-on-board-shorts/20410702-03.html. Give url or id.
- `country` (string, optional): The shipping country, as its code (NZ, US, GB, FR), from the shop's country picker. Default: the country of the link, else AU.
- `zipCode` (string, optional): The Australian postcode to deliver to, as the page's Delivery options panel takes it. Not used when the country is not Australia.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `brand` (string | null, required)
- `color` (string | null, required)
- `price` (number | null, required)
- `sizes` (array, required)
- `badges` (array, required)
- `colors` (array, required): The colours of the style, each a product of its own with its id.
- `coupon` (string | null, required): What the shopper must do to pay less than price, in the words of the page, for example "Any 2 Styles for $30". Null when the page shows none for this product.
- `images` (array, required)
- `rating` (number | null, required): Average stars, with one decimal as the page shows it. Null when no one rated it.
- `details` (array, required)
- `reviews` (array, required): The latest reviews, up to 8, as the page shows first.
- `rewards` (string | null, required): What City Beach Rewards members get, in the words of the page: the points of this product, and the offer of a first order.
- `currency` (string | null, required)
- `delivery` (string | null, required): The first available delivery, in the words of the page, with its time and cost.
- `ships_to` (string | null, required): The country the site names, with the postcode of the Delivery options panel ("Australia, 4000").
- `condition` (string | null, required): Null: the page states no condition.
- `breadcrumb` (array, required)
- `list_price` (number | null, required): The struck-through price. Null when the page strikes none.
- `price_text` (string | null, required)
- `promotions` (array, required): Every promotion line of the page, labels such as "*Promo Exclusion" included.
- `rating_max` (integer, required)
- `availability` (string | null, required): "Out Of Stock" on a sold-out product, else the line of the page on the delivery to the place of ships_to ("Standard Shipping available"). Null when the page shows neither.
- `review_count` (integer | null, required)
- `size_and_fit` (string | null, required)
- `shipping_price` (number | null, required): The price of the delivery in delivery, in currency. Null when the page shows none, or one that depends on a condition.
- `delivery_options` (array, required)
- `rating_breakdown` (array, required)
- `delivery_and_returns` (string | null, required)

## FAQ

### What does "Get City Beach product" do?

Read one product of City Beach (citybeach.com, the Australian surf, skate and fashion shop) from its link or its product number, as Search City Beach products and List City Beach deals return them: name, brand, price, the struck-through price, the coupon (a multi-buy offer), every promotion label, badges, pictures, rating with its breakdown, review count and the latest 8 reviews, the colours with their own product numbers, the sizes with their stock, details, size and fit, delivery and returns, and the rewards offer. availability says "Out Of Stock" on a sold-out product, else which delivery is available. For Australia, delivery_options are the lines of the page's Delivery options panel for a postcode (4000, Brisbane, when none is given); delivery and shipping_price are the first available one. country sets another of the shop's shipping countries: the price is then that of its store, in its currency, and the delivery is the line of its shipping table when the page has one; shipping_price is null when the cost depends on a condition. ships_to names the place. A product the shop does not have, or does not sell in that country, fails with cause not_found.

### How do I automatically get City Beach product on citybeach.com?

Ask an AI agent connected to Reduck to run reduck/citybeach.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citybeach.com/get-product

### Is there a citybeach.com API to get City Beach product?

You do not need one. "Get City Beach product" drives the real citybeach.com pages in a browser, so it works whether or not citybeach.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country, zipCode.

### What does it return?

It returns id, url, name, brand, color, price, sizes, badges, colors, coupon, images, rating, details, reviews, rewards, currency, delivery, ships_to, condition, breadcrumb, list_price, price_text, promotions, rating_max, availability, review_count, size_and_fit, shipping_price, delivery_options, rating_breakdown, delivery_and_returns.

### Do I need to be logged in to citybeach.com?

No. It only uses pages of citybeach.com that are reachable without signing in.

### Does it change anything on citybeach.com, or only read data?

It only reads. It looks things up on citybeach.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/citybeach.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/citybeach.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/citybeach.com/get-product
