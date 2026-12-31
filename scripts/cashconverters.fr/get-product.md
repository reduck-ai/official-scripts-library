# Get Cash Converters France product

Automatically get Cash Converters France product on cashconverters.fr. Read one second-hand product of Cash Converters France (cashconverters.fr) from its link or its id, as Search Cash Converters France products returns them: name, price in euros of the offer the page selects (the cheapest), condition in the page's words (such as "Très bon état"), offer_note (what the shop writes about that item, such as "850 charges" or "sans boite"), store (the shop that sells it, with its link and town), offers (every offer of the product with its price, condition and shop), images, availability and delivery (the home delivery line), delivery_info (home delivery, store pickup and returns), warranty, promises, attributes and breadcrumb. A product that every shop has sold keeps its page: price is then null, offers is empty and availability says that no offer is available. The site gives the delivery price at checkout only, so shipping_price is null. It has no ratings or reviews, and strikes through no earlier price. The shop asks for a place only at checkout, so no postcode or country can be set. A link that leads to no product fails with cause not_found. Texts are in French.

- Site: cashconverters.fr
- Address: `reduck/cashconverters.fr/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/cashconverters.fr/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/cashconverters.fr/get-product
```

## Input

- `id` (string, optional): The end of the product's link, as search-products gives it, e.g. apple-iphone-13-128-go-vert-25550251. Give url or id.
- `url` (string, optional): The product's link, e.g. https://www.cashconverters.fr/product/apple-iphone-13-128-go-vert-25550251. Give url or id.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required): The price of the offer the page selects. Null when no offer is left.
- `coupon` (string | null, required): Always null: the product page shows none.
- `images` (array, required)
- `offers` (array, required)
- `rating` (number | null, required): Always null: the site has no ratings.
- `currency` (string | null, required)
- `delivery` (string | null, required): The home delivery line. Null when no offer is left.
- `ships_to` (string | null, required): Always null: the page names no place.
- `condition` (string | null, required): The condition of the selected offer.
- `list_price` (number | null, required): Always null: the site strikes through no price.
- `availability` (string | null, required): The home delivery line, or the page's line that says no offer is available.
- `review_count` (integer | null, required): Always null: the site has no reviews.
- `shipping_price` (number | null, required): Always null: the site gives it at checkout only.
- `store` (object | null, optional): The shop that sells the selected offer.
- `promises` (array, optional)
- `warranty` (string | null, optional)
- `attributes` (object, optional)
- `breadcrumb` (array, optional)
- `offer_note` (string | null, optional): What the shop writes about the item of the selected offer.
- `price_text` (string | null, optional)
- `delivery_info` (array, optional)

## FAQ

### What does "Get Cash Converters France product" do?

Read one second-hand product of Cash Converters France (cashconverters.fr) from its link or its id, as Search Cash Converters France products returns them: name, price in euros of the offer the page selects (the cheapest), condition in the page's words (such as "Très bon état"), offer_note (what the shop writes about that item, such as "850 charges" or "sans boite"), store (the shop that sells it, with its link and town), offers (every offer of the product with its price, condition and shop), images, availability and delivery (the home delivery line), delivery_info (home delivery, store pickup and returns), warranty, promises, attributes and breadcrumb. A product that every shop has sold keeps its page: price is then null, offers is empty and availability says that no offer is available. The site gives the delivery price at checkout only, so shipping_price is null. It has no ratings or reviews, and strikes through no earlier price. The shop asks for a place only at checkout, so no postcode or country can be set. A link that leads to no product fails with cause not_found. Texts are in French.

### How do I automatically get Cash Converters France product on cashconverters.fr?

Ask an AI agent connected to Reduck to run reduck/cashconverters.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.fr/get-product

### Is there a cashconverters.fr API to get Cash Converters France product?

You do not need one. "Get Cash Converters France product" drives the real cashconverters.fr pages in a browser, so it works whether or not cashconverters.fr offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, name, price, store, coupon, images, offers, rating, currency, delivery, promises, ships_to, warranty, condition, attributes, breadcrumb, list_price, offer_note, price_text, availability, review_count, delivery_info, shipping_price.

### Do I need to be logged in to cashconverters.fr?

No. It only uses pages of cashconverters.fr that are reachable without signing in.

### Does it change anything on cashconverters.fr, or only read data?

It only reads. It looks things up on cashconverters.fr and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/cashconverters.fr/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/cashconverters.fr/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/cashconverters.fr/get-product
