# Get a dealnews deal

Automatically get a dealnews deal on dealnews.com. Reads one deal of dealnews (dealnews.com) from its id (from list_deals or search-products) or its dealnews page URL: name, store, price line, price (rounded as the page shows it, and exact) and price before, the coupon the price needs with its codes, shipping line and price, condition such as Open-Box, whether it is expired, badges, verified time, picture and link to the store. The price already counts the coupon. Also the product it is about when dealnews names one (name, brand, the price of each store dealnews tracks, with stock and end date), the price analysis table, its features, the creators' picks, its details (code, expiry, published, popularity), tags and the related deals of the page. A store-wide sale has no product: its product fields and its price are null. A deal that dealnews replaced by a newer one fails with an error that names the page and the deal it now shows. The site has no delivery place to choose: deals are for the United States.

- Site: dealnews.com
- Address: `reduck/dealnews.com/get-product`
- Updated: 2026-12-29 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/dealnews.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/dealnews.com/get-product
```

## Input

- `id` (string, optional): The deal id from list_deals or search-products. Give id or url.
- `url` (string, optional): A dealnews page of the deal, https://www.dealnews.com/.../<id>.html or a /products/... page.

## Output

- `id` (string, required): dealnews id of the deal.
- `url` (string, required): The dealnews page read.
- `deal` (object, required): The deal card: the same values as the fields beside it, under their older names.
- `name` (string, required): The title of the deal.
- `price` (number | null, required): The price the page shows, which dealnews often rounds to the dollar. It already counts the coupon, when the deal needs one: without it, the store asks more. Null when the price line is not the price of one product, such as "Up to 80% off" or "2 for $15".
- `coupon` (string | null, required): What to do to get the price (a code, a coupon to clip, an in-cart discount), in the words of the deal. The price already counts it. Null when the deal names none.
- `images` (array, required): The picture of the deal.
- `rating` (number | null, required): Null: dealnews rates no product.
- `product` (object, required): The product the deal is about, as the page's schema.org data gives it; null fields for a store-wide sale.
- `currency` (string | null, required): USD, or null when price is null.
- `delivery` (string | null, required): The shipping line as written, such as "free shipping w/ $35".
- `ships_to` (string | null, required): Null: dealnews names no place, its deals are for the United States.
- `condition` (string | null, required): The condition the title or the tags state, such as Open-Box or Refurbished. Null when they state none.
- `list_price` (number | null, required): The struck-through price.
- `availability` (string | null, required): "expired" for a deal marked so, else its shipping or pickup line.
- `review_count` (integer | null, required): Null: dealnews shows no product reviews.
- `shipping_price` (number | null, required): 0 when shipping is free with no condition, its amount when given. Null when it depends on a condition (Prime, a minimum order) or is not given.
- `tags` (array, optional): The tags of the deal.
- `picks` (array, optional): Why dealnews creators picked it.
- `store` (string | null, optional): The store that sells it.
- `badges` (array, optional): The labels of the deal.
- `callout` (string | null, optional): The price line as written: "$26", "From $12", "$60 w/ Prime" (for Prime members), "Up to 80% off".
- `details` (array, optional): The details lines as written (code, expiry, published, verified, popularity).
- `related` (array, optional): The other deals of the page, in the shape of list_deals.
- `features` (array, optional): The bullet points of the deal.
- `verified` (string | null, optional): When dealnews last checked it, as written.
- `picked_by` (string | null, optional): The dealnews creator who picked it, as the page says.
- `store_url` (string | null, optional): The dealnews link that leads to the store's page.
- `is_expired` (boolean, optional): Whether the deal is marked expired.
- `description` (string | null, optional): dealnews' write-up of the deal.
- `price_exact` (number | null, optional): The price with its cents, from the label of the picture ($9.99 where the page shows $10). Null when the label gives no single price.
- `coupon_codes` (array, optional): The codes the page copies.
- `price_analysis` (array, optional): The table of what each store asks, or last asked, for the product. Empty when the page has none.

## FAQ

### What does "Get a dealnews deal" do?

Reads one deal of dealnews (dealnews.com) from its id (from list_deals or search-products) or its dealnews page URL: name, store, price line, price (rounded as the page shows it, and exact) and price before, the coupon the price needs with its codes, shipping line and price, condition such as Open-Box, whether it is expired, badges, verified time, picture and link to the store. The price already counts the coupon. Also the product it is about when dealnews names one (name, brand, the price of each store dealnews tracks, with stock and end date), the price analysis table, its features, the creators' picks, its details (code, expiry, published, popularity), tags and the related deals of the page. A store-wide sale has no product: its product fields and its price are null. A deal that dealnews replaced by a newer one fails with an error that names the page and the deal it now shows. The site has no delivery place to choose: deals are for the United States.

### How do I automatically get a dealnews deal on dealnews.com?

Ask an AI agent connected to Reduck to run reduck/dealnews.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealnews.com/get-product

### Is there a dealnews.com API to get a dealnews deal?

You do not need one. "Get a dealnews deal" drives the real dealnews.com pages in a browser, so it works whether or not dealnews.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, deal, name, tags, picks, price, store, badges, coupon, images, rating, callout, details, product, related, currency, delivery, features, ships_to, verified, condition, picked_by, store_url, is_expired, list_price, description, price_exact, availability, coupon_codes, review_count, price_analysis, shipping_price.

### Do I need to be logged in to dealnews.com?

No. It only uses pages of dealnews.com that are reachable without signing in.

### Does it change anything on dealnews.com, or only read data?

It only reads. It looks things up on dealnews.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/dealnews.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/dealnews.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/dealnews.com/get-product
