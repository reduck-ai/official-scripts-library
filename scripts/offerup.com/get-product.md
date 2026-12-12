# Get an OfferUp listing

Automatically get an OfferUp listing on offerup.com. Reads one listing of OfferUp, the US second-hand marketplace, from its URL or its id (from search-products): title, description, asking price in US dollars, firm price, condition code, state (listed, sold...), quantity, post date, location and distance, category, pickup and shipping options, every picture, and the seller (name, id, join date, business account). OfferUp listings have no rating or reviews of their own. A listing that does not exist fails with a user error.

- Site: offerup.com
- Address: `reduck/offerup.com/get-product`
- Updated: 2026-12-09 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/offerup.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/offerup.com/get-product
```

## Input

- `id` (string, optional): The listing id (a UUID) from search-products. Give url or id.
- `url` (string, optional): The listing page, https://offerup.com/item/detail/<id>, as search-products returns it.

## Output

- `id` (string, required)
- `url` (string, required)
- `title` (string, required)
- `price` (number | null, optional): Asking price in currency; null when the listing shows none.
- `state` (string | null, optional): The site's state of the listing, for example LISTED or SOLD.
- `images` (array, optional)
- `seller` (object | null, optional)
- `removed` (boolean | null, optional)
- `category` (string | null, optional)
- `currency` (string, optional)
- `latitude` (number | null, optional)
- `location` (string | null, optional): City and state, as the site shows it.
- `quantity` (integer | null, optional)
- `shipping` (boolean | null, optional)
- `image_url` (string | null, optional)
- `longitude` (number | null, optional)
- `posted_at` (string | null, optional): ISO date the listing was posted.
- `buy_it_now` (boolean | null, optional)
- `firm_price` (boolean | null, optional)
- `price_text` (string | null, optional): The price as the site gives it.
- `description` (string | null, optional)
- `local_pickup` (boolean | null, optional)
- `category_path` (array, optional)
- `condition_code` (integer | null, optional): The site's condition code of the listing (for example 100), as its data gives it.
- `distance_miles` (number | null, optional): Distance from the browser's OfferUp location.
- `original_price` (number | null, optional): The price the listing was posted at, as the site gives it.
- `shipping_price` (number | null, optional)
- `availability_confirmed_at` (string | null, optional): ISO date the seller last confirmed the item is available.

## FAQ

### What does "Get an OfferUp listing" do?

Reads one listing of OfferUp, the US second-hand marketplace, from its URL or its id (from search-products): title, description, asking price in US dollars, firm price, condition code, state (listed, sold...), quantity, post date, location and distance, category, pickup and shipping options, every picture, and the seller (name, id, join date, business account). OfferUp listings have no rating or reviews of their own. A listing that does not exist fails with a user error.

### How do I automatically get an OfferUp listing on offerup.com?

Ask an AI agent connected to Reduck to run reduck/offerup.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/offerup.com/get-product

### Is there a offerup.com API to get an OfferUp listing?

You do not need one. "Get an OfferUp listing" drives the real offerup.com pages in a browser, so it works whether or not offerup.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, url, price, state, title, images, seller, removed, category, currency, latitude, location, quantity, shipping, image_url, longitude, posted_at, buy_it_now, firm_price, price_text, description, local_pickup, category_path, condition_code, distance_miles, original_price, shipping_price, availability_confirmed_at.

### Do I need to be logged in to offerup.com?

No. It only uses pages of offerup.com that are reachable without signing in.

### Does it change anything on offerup.com, or only read data?

It only reads. It looks things up on offerup.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/offerup.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/offerup.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/offerup.com/get-product
