# Get a Facebook Marketplace listing

Automatically get a Facebook Marketplace listing on facebook.com. Read one Facebook Marketplace listing, signed out, from its link or id: title, price and the price before a reduction, currency, all photos, condition, description, category, place, listing date, status (available, pending, sold), delivery options and shipping price when offered, and the seller's rating and rating count when public. A listing that is removed or not shown to visitors returns an error. Facebook serves only a few Marketplace pages to one signed-out browser: when it sends the browser to its sign-in page, the run fails as blocked and should be retried from another browser.

- Site: facebook.com
- Address: `reduck/facebook.com/get-product`
- Updated: 2026-12-19 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/facebook.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/facebook.com/get-product
```

## Input

- `url` (string, required): The listing's link (facebook.com/marketplace/item/<id>/) or its id, as search-products returns them.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `status` (string | null, optional)
- `category` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `location` (string | null, optional)
- `condition` (string | null, optional)
- `listed_at` (string | null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional): Sold or Pending when the listing says so; null when it is available.
- `review_count` (integer | null, optional)
- `delivery_types` (array, optional)
- `shipping_price` (number | null, optional)

## FAQ

### What does "Get a Facebook Marketplace listing" do?

Read one Facebook Marketplace listing, signed out, from its link or id: title, price and the price before a reduction, currency, all photos, condition, description, category, place, listing date, status (available, pending, sold), delivery options and shipping price when offered, and the seller's rating and rating count when public. A listing that is removed or not shown to visitors returns an error. Facebook serves only a few Marketplace pages to one signed-out browser: when it sends the browser to its sign-in page, the run fails as blocked and should be retried from another browser.

### How do I automatically get a Facebook Marketplace listing on facebook.com?

Ask an AI agent connected to Reduck to run reduck/facebook.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/get-product

### Is there a facebook.com API to get a Facebook Marketplace listing?

You do not need one. "Get a Facebook Marketplace listing" drives the real facebook.com pages in a browser, so it works whether or not facebook.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, price, images, rating, status, category, currency, delivery, location, condition, listed_at, list_price, price_text, description, availability, review_count, delivery_types, shipping_price.

### Do I need to be logged in to facebook.com?

No. It only uses pages of facebook.com that are reachable without signing in.

### Does it change anything on facebook.com, or only read data?

It only reads. It looks things up on facebook.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/facebook.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/facebook.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/facebook.com/get-product
