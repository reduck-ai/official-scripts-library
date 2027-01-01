# Get Chrono24 watch

Automatically get Chrono24 watch on chrono24.com. Fetch one watch listing of Chrono24 (chrono24.com, prices for the United States) by its id or its link. Returns its name (the model, then the seller's title), brand, reference number, price, condition, pictures, description, every row of its details (caliber, case, bracelet, functions), shipping price, delivery line and estimate, stock line, the price of the optional Chrono24 certification, whether the seller takes price suggestions, and the seller with its badges. A listing is one watch of one seller: rating and review_count are the seller's, null for a private seller. shipping_price is null when the page gives no amount (Excl. shipping). country sets the delivery country, which changes the price and shipping; when the seller does not deliver there, notice, availability and delivery say so in the page's words. ships_to is the country the page delivers to. A listing that is gone fails with an error that says which page its link opens.

- Site: chrono24.com
- Address: `reduck/chrono24.com/get-product`
- Updated: 2026-12-31 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/chrono24.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/chrono24.com/get-product
```

## Input

- `id` (string, optional): The id of the listing (50347601), from Search Chrono24 watches. Give id or url.
- `url` (string, optional): The link of the listing, which ends in --id<number>.htm. Give id or url.
- `country` (string, optional): Delivery country, as a code of the site's Shipping to list (FR). Default US.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): The model, then the seller's title.
- `price` (number | null, required): Null when the page shows no amount.
- `coupon` (string | null, required): Null: a listing shows no coupon.
- `images` (array, required)
- `rating` (number | null, required): The seller's average rating out of 5. Null when the page shows none.
- `seller` (object, required)
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line, then the delivery estimate, in the page's words. The notice when the watch is not delivered to this country.
- `ships_to` (string | null, required)
- `condition` (string | null, required)
- `list_price` (number | null, required): The price struck through beside price. Null when there is none.
- `availability` (string | null, required): The notice when there is one, else the stock line (Item is in stock), else the delivery line.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): 0 when shipping is free, null when the page gives no amount.
- `brand` (string | null, optional)
- `model` (string, optional)
- `title` (string | null, optional)
- `notice` (string | null, optional): What the page says when the watch cannot be bought or delivered to this country.
- `can_buy` (boolean, optional)
- `sections` (array, optional)
- `reference` (string | null, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional): The line under the name: condition, year, box, papers.
- `negotiable` (boolean, optional)
- `price_text` (string | null, optional)
- `stock_text` (string | null, optional)
- `description` (string | null, optional)
- `certification` (object | null, optional)
- `shipping_text` (string | null, optional)
- `seller_reviews` (array | null, optional): The first reviews of the seller that the page shows, up to 5. Empty for a private seller, null when they did not load.
- `delivery_estimate` (string | null, optional)

## FAQ

### What does "Get Chrono24 watch" do?

Fetch one watch listing of Chrono24 (chrono24.com, prices for the United States) by its id or its link. Returns its name (the model, then the seller's title), brand, reference number, price, condition, pictures, description, every row of its details (caliber, case, bracelet, functions), shipping price, delivery line and estimate, stock line, the price of the optional Chrono24 certification, whether the seller takes price suggestions, and the seller with its badges. A listing is one watch of one seller: rating and review_count are the seller's, null for a private seller. shipping_price is null when the page gives no amount (Excl. shipping). country sets the delivery country, which changes the price and shipping; when the seller does not deliver there, notice, availability and delivery say so in the page's words. ships_to is the country the page delivers to. A listing that is gone fails with an error that says which page its link opens.

### How do I automatically get Chrono24 watch on chrono24.com?

Ask an AI agent connected to Reduck to run reduck/chrono24.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chrono24.com/get-product

### Is there a chrono24.com API to get Chrono24 watch?

You do not need one. "Get Chrono24 watch" drives the real chrono24.com pages in a browser, so it works whether or not chrono24.com offers an API for this.

### What information do I need to provide?

Optional: id, url, country.

### What does it return?

It returns id, url, name, brand, model, price, title, coupon, images, notice, rating, seller, can_buy, currency, delivery, sections, ships_to, condition, reference, breadcrumb, highlights, list_price, negotiable, price_text, stock_text, description, availability, review_count, certification, shipping_text, seller_reviews, shipping_price, delivery_estimate.

### Do I need to be logged in to chrono24.com?

No. It only uses pages of chrono24.com that are reachable without signing in.

### Does it change anything on chrono24.com, or only read data?

It only reads. It looks things up on chrono24.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/chrono24.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/chrono24.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/chrono24.com/get-product
