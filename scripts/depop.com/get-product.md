# Get Depop product

Automatically get Depop product on depop.com. Read one Depop listing from its URL or slug (as Search Depop products returns them): title, brand, category, the seller's description, price with its currency and whether it includes Depop's marketplace fee (Depop includes it in some US states only), price before a discount and the discount when the seller reduced it, sizes with their stock, condition, colours, location, likes, status, all pictures, and the seller (username, items sold, last active, usual shipping days, rating and review count) with the recent reviews the page shows. rating and review_count are the seller's: Depop rates sellers, not items. Depop shows the shipping price only at checkout, so shipping_price is null. A listing that does not exist fails with cause "not_found". Depop refuses some datacenter addresses: run it on a cloud browser with a US address (browser "cloud", country "US"). When Depop refuses the browser, the run fails with cause "blocked": run it again on another browser.

- Site: depop.com
- Address: `reduck/depop.com/get-product`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/depop.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/depop.com/get-product
```

## Input

- `url` (string, required): The listing's URL (https://www.depop.com/products/<slug>/) or its slug alone, as Search Depop products returns them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required): The listing's title, as the page writes it.
- `slug` (string, required)
- `price` (number | null, required): The price the page shows, without shipping. Depop includes its marketplace fee in it in some US states only: see price_includes_fee.
- `images` (array, required)
- `rating` (number | null, required): The seller's average rating out of 5. Null when nobody rated the seller.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the page shows no delivery line.
- `condition` (string | null, required): The condition as the page writes it (Excellent condition).
- `availability` (string | null, required): Null: the page shows no stock or delivery line; see status and sizes.
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: Depop shows the shipping price only at checkout.
- `brand` (string | null, optional)
- `sizes` (array, optional)
- `seller` (object | null, optional)
- `status` (string | null, optional): Depop's status of the listing, e.g. STATUS_ONSALE or STATUS_SOLD.
- `colours` (array, optional)
- `reviews` (array | null, optional): The seller's recent reviews the page shows (up to 3). Null when they did not load.
- `category` (string | null, optional)
- `location` (string | null, optional)
- `like_count` (integer | null, optional)
- `list_price` (number | null, optional): The struck-through price, when the seller reduced it.
- `description` (string | null, optional)
- `condition_id` (string | null, optional)
- `price_includes_fee` (boolean | null, optional): True when the page writes incl. marketplace fee beside the price; false when the fee is added at checkout.
- `discount_percentage` (integer | null, optional): The discount badge's percentage (93% OFF).

## FAQ

### What does "Get Depop product" do?

Read one Depop listing from its URL or slug (as Search Depop products returns them): title, brand, category, the seller's description, price with its currency and whether it includes Depop's marketplace fee (Depop includes it in some US states only), price before a discount and the discount when the seller reduced it, sizes with their stock, condition, colours, location, likes, status, all pictures, and the seller (username, items sold, last active, usual shipping days, rating and review count) with the recent reviews the page shows. rating and review_count are the seller's: Depop rates sellers, not items. Depop shows the shipping price only at checkout, so shipping_price is null. A listing that does not exist fails with cause "not_found". Depop refuses some datacenter addresses: run it on a cloud browser with a US address (browser "cloud", country "US"). When Depop refuses the browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Depop product on depop.com?

Ask an AI agent connected to Reduck to run reduck/depop.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/depop.com/get-product

### Is there a depop.com API to get Depop product?

You do not need one. "Get Depop product" drives the real depop.com pages in a browser, so it works whether or not depop.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, slug, brand, price, sizes, images, rating, seller, status, colours, reviews, category, currency, delivery, location, condition, like_count, list_price, description, availability, condition_id, review_count, shipping_price, price_includes_fee, discount_percentage.

### Do I need to be logged in to depop.com?

No. It only uses pages of depop.com that are reachable without signing in.

### Does it change anything on depop.com, or only read data?

It only reads. It looks things up on depop.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/depop.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/depop.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/depop.com/get-product
