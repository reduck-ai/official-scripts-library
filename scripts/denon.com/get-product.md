# Get Denon product

Automatically get Denon product on denon.com. Read one product of Denon (denon.com) from its URL or its product id (for example 300609 or 300609-refurbished): name, tagline, description, price and currency, the MSRP it is reduced from, badge ("Sale", "Refurbished", "Archived"), condition when it is refurbished, availability as the page writes it, the delivery line and its price, whether it can be added to the cart, colors with their stock, images, every specification by group, breadcrumbs, and its reviews as the page shows them: average rating, review count, star distribution and the first page of reviews (5). country picks the store, as Denon's country picker does: the store of the URL by default, or US with an id. CA, GB, DE, AT, FR, NL and BE also sell online; other countries show no price. ships_to is the country the page names. A product that the store of that country does not list fails with an error that says so. An archived product has no price.

- Site: denon.com
- Address: `reduck/denon.com/get-product`
- Updated: 2026-12-25 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/denon.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/denon.com/get-product
```

## Input

- `id` (string, optional): The Denon product id, as search-products and list_deals return it, for example 300609, 300609-refurbished or BN1031-SF. Ids differ between countries: give the country it was found in. Give url or id.
- `url` (string, optional): The product page, as search-products and list_deals return it (https://www.denon.com/en-us/product/...). Give url or id.
- `country` (string, optional): The country to deliver to, as a two-letter code, as Denon's country picker sets it. Default: the country of the url, or US with an id. Denon sells online in US, CA, GB, DE, AT, FR, NL and BE; other countries get a page with no price. A product Denon does not list in that country is refused.

## Output

- `id` (string | null, required)
- `sku` (string, required): The variant the page shows, for example 300609-01-00-101.
- `url` (string, required)
- `name` (string | null, required)
- `price` (number | null, required): Null when the page shows no price: an archived product, or a country where Denon does not sell online.
- `colors` (array, required)
- `images` (array, required)
- `reviews` (array | null, required): The first page of reviews the page shows (5, in the page's order). Null when they did not load.
- `currency` (string | null, required): USD, CAD, GBP or EUR. Null without a price.
- `specifications` (array, required)
- `rating` (number | null, optional): Average stars out of 5, as the page shows it (one decimal). Null when the product has no review.
- `tagline` (string | null, optional)
- `delivery` (string | null, optional): The delivery line of the page, for example "Free shipping".
- `ships_to` (string | null, optional): The country the page names, for example "United States".
- `condition` (string | null, optional): "Refurbished" on a refurbished product, in the store's words. Null on the others.
- `deal_label` (string | null, optional): As the store writes it: Sale, New, Refurbished, Archived; null when none.
- `list_price` (number | null, optional): The MSRP it is reduced from, when the page shows one.
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, for example "In Stock", "Limited Stock" or "Out of Stock"; null when the page shows none.
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional): 0 when the page says delivery is free. Null when it shows no delivery line.
- `can_add_to_cart` (boolean, optional)
- `list_price_text` (string | null, optional)
- `list_price_label` (string | null, optional): For example MSRP.
- `rating_distribution` (object | null, optional): Number of reviews for each star count, keys 1 to 5.

## FAQ

### What does "Get Denon product" do?

Read one product of Denon (denon.com) from its URL or its product id (for example 300609 or 300609-refurbished): name, tagline, description, price and currency, the MSRP it is reduced from, badge ("Sale", "Refurbished", "Archived"), condition when it is refurbished, availability as the page writes it, the delivery line and its price, whether it can be added to the cart, colors with their stock, images, every specification by group, breadcrumbs, and its reviews as the page shows them: average rating, review count, star distribution and the first page of reviews (5). country picks the store, as Denon's country picker does: the store of the URL by default, or US with an id. CA, GB, DE, AT, FR, NL and BE also sell online; other countries show no price. ships_to is the country the page names. A product that the store of that country does not list fails with an error that says so. An archived product has no price.

### How do I automatically get Denon product on denon.com?

Ask an AI agent connected to Reduck to run reduck/denon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/get-product

### Is there a denon.com API to get Denon product?

You do not need one. "Get Denon product" drives the real denon.com pages in a browser, so it works whether or not denon.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, sku, url, name, price, colors, images, rating, reviews, tagline, currency, delivery, ships_to, condition, deal_label, list_price, price_text, breadcrumbs, description, availability, review_count, shipping_price, specifications, can_add_to_cart, list_price_text, list_price_label, rating_distribution.

### Do I need to be logged in to denon.com?

No. It only uses pages of denon.com that are reachable without signing in.

### Does it change anything on denon.com, or only read data?

It only reads. It looks things up on denon.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/denon.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/denon.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/denon.com/get-product
