# Get Kijiji ad

Automatically get Kijiji ad on kijiji.ca. Read one Kijiji.ca classified ad from its link or its ad id, optionally with a Canadian postal code set as Kijiji's location picker sets it: title, price in Canadian dollars (null when the ad asks to be contacted, is free or is a swap) and its price type, the earlier price when the seller lowered it, all pictures, full description, the ad's attributes as Kijiji labels them (condition, brand, size, transaction options such as shipping or payment), condition, category path, place and address, posting and update dates, view count, ad status, the place the page is set to, and the seller: name, type, verified badge, member since, and the seller's rating and review count as the ad shows them. An ad that was removed or never existed fails with an error that says so.

- Site: kijiji.ca
- Address: `reduck/kijiji.ca/get-product`
- Updated: 2026-12-21 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/kijiji.ca/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/kijiji.ca/get-product
```

## Input

- `id` (string, optional): The ad's id, instead of its link.
- `url` (string, optional): The ad's link on kijiji.ca, as search-products returns it.
- `zipCode` (string, optional): A Canadian postal code ("M5V 2T6"), set as Kijiji's location picker sets it.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, optional)
- `views` (integer | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `seller` (object | null, optional)
- `status` (string | null, optional)
- `ad_type` (string | null, optional)
- `address` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (null, optional)
- `location` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `posted_at` (string | null, optional)
- `attributes` (array, optional)
- `list_price` (number | null, optional)
- `price_drop` (boolean, optional)
- `price_type` (string | null, optional)
- `category_id` (integer | null, optional)
- `description` (string | null, optional)
- `availability` (null, optional)
- `review_count` (integer | null, optional)
- `category_path` (array, optional)
- `shipping_price` (null, optional)
- `first_posted_at` (string | null, optional)

## FAQ

### What does "Get Kijiji ad" do?

Read one Kijiji.ca classified ad from its link or its ad id, optionally with a Canadian postal code set as Kijiji's location picker sets it: title, price in Canadian dollars (null when the ad asks to be contacted, is free or is a swap) and its price type, the earlier price when the seller lowered it, all pictures, full description, the ad's attributes as Kijiji labels them (condition, brand, size, transaction options such as shipping or payment), condition, category path, place and address, posting and update dates, view count, ad status, the place the page is set to, and the seller: name, type, verified badge, member since, and the seller's rating and review count as the ad shows them. An ad that was removed or never existed fails with an error that says so.

### How do I automatically get Kijiji ad on kijiji.ca?

Ask an AI agent connected to Reduck to run reduck/kijiji.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kijiji.ca/get-product

### Is there a kijiji.ca API to get Kijiji ad?

You do not need one. "Get Kijiji ad" drives the real kijiji.ca pages in a browser, so it works whether or not kijiji.ca offers an API for this.

### What information do I need to provide?

Optional: id, url, zipCode.

### What does it return?

It returns id, url, name, price, views, images, rating, seller, status, ad_type, address, currency, delivery, location, ships_to, condition, posted_at, attributes, list_price, price_drop, price_type, category_id, description, availability, review_count, category_path, shipping_price, first_posted_at.

### Do I need to be logged in to kijiji.ca?

No. It only uses pages of kijiji.ca that are reachable without signing in.

### Does it change anything on kijiji.ca, or only read data?

It only reads. It looks things up on kijiji.ca and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/kijiji.ca/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/kijiji.ca/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/kijiji.ca/get-product
