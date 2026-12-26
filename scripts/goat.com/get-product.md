# Get GOAT product

Automatically get GOAT product on goat.com. Reads one product of GOAT (goat.com) from the url that search-products returns (https://www.goat.com/sneakers/<slug> or /apparel/<slug>; a /product/<slug> link is also accepted) or from its slug. Returns its name, nickname, SKU, brand, silhouette, colorway, colors, designer, materials, gender, category, release date, season, description, pictures and retail price. Give country (for example NL) for the prices of the country to ship to; ships_to names the country the prices are for, and delivery is what the page writes on the costs of delivery there, null for a country it says nothing on. GOAT takes no postcode. A country it does not ship to gives an error. sizes is the buy bar of the page: each size with what the page writes under it, a price such as "$35", "Offer" when no seller asks, or "Currently Unavailable". price is the price of the size the bar selects when the page loads (selected_size), which is often not the shopper's size: read the shopper's size in sizes. size_offers gives, for each size and condition (new, new with defects, used, and the box condition), the lowest ask when the item ships to GOAT for verification, the ask of a pre-verified item that ships at once, and the last sold price. GOAT shows no rating, review, stock line or delivery price on the product page, so these fields are null. A slug GOAT does not have gives an error. Prices are asks of sellers and change often.

- Site: goat.com
- Address: `reduck/goat.com/get-product`
- Updated: 2026-12-25 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/goat.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/goat.com/get-product
```

## Input

- `url` (string, optional): A GOAT product page: https://www.goat.com/sneakers/<slug> or https://www.goat.com/apparel/<slug>, as the url of search-products. A https://www.goat.com/product/<slug> link is also accepted.
- `slug` (string, optional): The slug of a product, as search-products returns it, e.g. stan-smith-white-dark-blue-id2006. Used when url is not given.
- `country` (string, optional): The country to ship to, as an ISO 3166-1 alpha-2 code (e.g. "NL"), as set in GOAT's location picker: it changes the prices and the delivery line. Without it, GOAT takes the country the browser is in. A country GOAT does not ship to gives an error.

## Output

- `id` (string, required)
- `url` (string, required): The page read: /sneakers/<slug>, or /apparel/<slug> when the url given was one.
- `name` (string | null, required)
- `slug` (string, required)
- `price` (number | null, required): The price of the size the buy bar selects when the page loads (selected_size), for the country of ships_to: the lowest ask of a seller in that size, shipped to GOAT for verification before it ships to the buyer. Null when that size shows no price (Offer or Currently Unavailable).
- `sizes` (array, required): The buy bar: one row per size, in size order, with what the page writes under it.
- `images` (array, required): The pictures of the page's gallery, in its order.
- `rating` (number | null, required): Always null: GOAT shows no rating.
- `currency` (string | null, required): The currency of price, e.g. USD. Null when price is null.
- `delivery` (string | null, required): What the buy panel writes on delivery to the country of ships_to, e.g. "Your shopping region is United States. Applicable costs included with no additional charges upon delivery." Null when the panel says nothing on it, as for a country GOAT makes no such promise for or a product nobody can buy.
- `ships_to` (string | null, required): The country GOAT's location picker is set to, by its name there, e.g. United States: the prices and the delivery line are for it.
- `condition` (string | null, required): Always null: the buy bar states no condition for its price. size_offers gives the condition of each ask.
- `size_offers` (array, required): Each size and condition GOAT has data for, with its asks, as the page's buy panel offers them. A size can have several rows (a pair with a damaged box beside one in good condition).
- `availability` (string | null, required): Always null: GOAT's page shows no stock or delivery line. See sizes and size_offers.
- `review_count` (integer | null, required): Always null: GOAT shows no review.
- `shipping_price` (number | null, required): Always null: the product page shows no delivery price as a figure (see delivery; GOAT shows it at checkout).
- `sku` (string | null, optional): The manufacturer's style code.
- `brand` (string | null, optional)
- `color` (string | null, optional)
- `gender` (array, optional): e.g. men, women, youth.
- `season` (string | null, optional)
- `status` (string | null, optional)
- `midsole` (string | null, optional)
- `category` (string | null, optional): e.g. shoes, clothing, accessories.
- `colorway` (string | null, optional): e.g. Cloud White/Dark Blue/Crystal White.
- `designer` (string | null, optional)
- `nickname` (string | null, optional)
- `categories` (array, optional)
- `price_text` (string | null, optional): What the buy bar writes under the selected size: a price such as "$35", "Offer" (no seller asks; the shopper can make an offer) or "Currently Unavailable" (the product cannot be bought or offered on).
- `silhouette` (string | null, optional)
- `size_range` (array, optional): Every size the product exists in, as GOAT writes it in its data.
- `description` (string | null, optional): The product's story, as the page shows it.
- `product_type` (string | null, optional): e.g. sneakers, tops.
- `release_date` (string | null, optional): ISO 8601.
- `retail_price` (number | null, optional): The product's retail price. Null when GOAT does not know it.
- `selected_size` (string | null, optional): The size the buy bar selects when the page loads, as the bar writes it.
- `upper_material` (string | null, optional)

## FAQ

### What does "Get GOAT product" do?

Reads one product of GOAT (goat.com) from the url that search-products returns (https://www.goat.com/sneakers/<slug> or /apparel/<slug>; a /product/<slug> link is also accepted) or from its slug. Returns its name, nickname, SKU, brand, silhouette, colorway, colors, designer, materials, gender, category, release date, season, description, pictures and retail price. Give country (for example NL) for the prices of the country to ship to; ships_to names the country the prices are for, and delivery is what the page writes on the costs of delivery there, null for a country it says nothing on. GOAT takes no postcode. A country it does not ship to gives an error. sizes is the buy bar of the page: each size with what the page writes under it, a price such as "$35", "Offer" when no seller asks, or "Currently Unavailable". price is the price of the size the bar selects when the page loads (selected_size), which is often not the shopper's size: read the shopper's size in sizes. size_offers gives, for each size and condition (new, new with defects, used, and the box condition), the lowest ask when the item ships to GOAT for verification, the ask of a pre-verified item that ships at once, and the last sold price. GOAT shows no rating, review, stock line or delivery price on the product page, so these fields are null. A slug GOAT does not have gives an error. Prices are asks of sellers and change often.

### How do I automatically get GOAT product on goat.com?

Ask an AI agent connected to Reduck to run reduck/goat.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goat.com/get-product

### Is there a goat.com API to get GOAT product?

You do not need one. "Get GOAT product" drives the real goat.com pages in a browser, so it works whether or not goat.com offers an API for this.

### What information do I need to provide?

Optional: url, slug, country.

### What does it return?

It returns id, sku, url, name, slug, brand, color, price, sizes, gender, images, rating, season, status, midsole, category, colorway, currency, delivery, designer, nickname, ships_to, condition, categories, price_text, silhouette, size_range, description, size_offers, availability, product_type, release_date, retail_price, review_count, selected_size, shipping_price, upper_material.

### Do I need to be logged in to goat.com?

No. It only uses pages of goat.com that are reachable without signing in.

### Does it change anything on goat.com, or only read data?

It only reads. It looks things up on goat.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/goat.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goat.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/goat.com/get-product
