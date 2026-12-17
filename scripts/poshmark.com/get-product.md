# Get Poshmark listing

Automatically get Poshmark listing on poshmark.com. Read one Poshmark (US) listing from its URL or id: title, price, original price, price drop line, all pictures, description, brand, size and sizes, condition as the page writes it, colors, category, shipping price and line, inventory status, likes, comments, and the seller (handle, items sold, last active). Poshmark shows no product rating, so rating and review_count are null. A link that is not a listing fails with a user error. When Poshmark refuses this browser, the run fails with cause "blocked": run it again on another browser.

- Site: poshmark.com
- Address: `reduck/poshmark.com/get-product`
- Updated: 2026-12-16 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/poshmark.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/poshmark.com/get-product
```

## Input

- `url` (string, required): The listing's URL (https://poshmark.com/listing/...-<id>), or its id from Search Poshmark listings.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, required)
- `size` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `colors` (array, optional)
- `images` (array, optional)
- `rating` (number | null, optional): Null: a Poshmark listing shows no rating.
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `comments` (array, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `condition` (string | null, optional)
- `department` (string | null, optional)
- `like_count` (integer | null, optional)
- `list_price` (number | null, optional): The struck-through original price, when the page shows one.
- `price_drop` (string | null, optional): The page's price drop line, e.g. Price dropped from $100.
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `published_at` (string | null, optional)
- `review_count` (integer | null, optional)
- `seller_since` (string | null, optional)
- `comment_count` (integer | null, optional)
- `subcategories` (array, optional)
- `shipping_price` (number | null, optional)
- `inventory_status` (string | null, optional)
- `price_drop_percentage` (number | null, optional)
- `seller_last_active_at` (string | null, optional)

## FAQ

### What does "Get Poshmark listing" do?

Read one Poshmark (US) listing from its URL or id: title, price, original price, price drop line, all pictures, description, brand, size and sizes, condition as the page writes it, colors, category, shipping price and line, inventory status, likes, comments, and the seller (handle, items sold, last active). Poshmark shows no product rating, so rating and review_count are null. A link that is not a listing fails with a user error. When Poshmark refuses this browser, the run fails with cause "blocked": run it again on another browser.

### How do I automatically get Poshmark listing on poshmark.com?

Ask an AI agent connected to Reduck to run reduck/poshmark.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/poshmark.com/get-product

### Is there a poshmark.com API to get Poshmark listing?

You do not need one. "Get Poshmark listing" drives the real poshmark.com pages in a browser, so it works whether or not poshmark.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, size, brand, price, sizes, colors, images, rating, seller, category, comments, currency, delivery, condition, department, like_count, list_price, price_drop, description, availability, published_at, review_count, seller_since, comment_count, subcategories, shipping_price, inventory_status, price_drop_percentage, seller_last_active_at.

### Do I need to be logged in to poshmark.com?

No. It only uses pages of poshmark.com that are reachable without signing in.

### Does it change anything on poshmark.com, or only read data?

It only reads. It looks things up on poshmark.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/poshmark.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/poshmark.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/poshmark.com/get-product
