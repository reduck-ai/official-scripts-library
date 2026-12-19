# Get Angus & Coote product

Automatically get Angus & Coote product on anguscoote.com.au. Read one product of Angus & Coote (anguscoote.com.au, Australia) from its URL: item number, name, description, price and the regular price when it is on sale (with their labels as the site writes them), currency, pictures, the stock line (for example "Available Now"), badge, the other sizes with their links, the jewellery details of its table (centre stone, clarity, colour, carat weight) and the reviews the page shows. A link that leads to another product is refused with the product it led to. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

- Site: anguscoote.com.au
- Address: `reduck/anguscoote.com.au/get-product`
- Updated: 2026-12-18 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/anguscoote.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/anguscoote.com.au/get-product
```

## Input

- `url` (string, required): The product's URL, as Search Angus & Coote products gives it, for example https://www.anguscoote.com.au/9ct-two-tone-gold-138-carats-tw-lab-grown-diamond-ring-8045174.

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Null when no one reviewed it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price of its own.
- `flag` (string | null, optional)
- `size` (string | null, optional)
- `sizes` (array, optional)
- `details` (object, optional)
- `reviews` (array, optional)
- `gemstone` (string | null, optional)
- `material` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `price_label` (string | null, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get Angus & Coote product" do?

Read one product of Angus & Coote (anguscoote.com.au, Australia) from its URL: item number, name, description, price and the regular price when it is on sale (with their labels as the site writes them), currency, pictures, the stock line (for example "Available Now"), badge, the other sizes with their links, the jewellery details of its table (centre stone, clarity, colour, carat weight) and the reviews the page shows. A link that leads to another product is refused with the product it led to. When the site refuses this browser, the run fails with cause "blocked": run it again on a different browser.

### How do I automatically get Angus & Coote product on anguscoote.com.au?

Ask an AI agent connected to Reduck to run reduck/anguscoote.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anguscoote.com.au/get-product

### Is there a anguscoote.com.au API to get Angus & Coote product?

You do not need one. "Get Angus & Coote product" drives the real anguscoote.com.au pages in a browser, so it works whether or not anguscoote.com.au offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, flag, name, size, price, sizes, images, rating, details, reviews, currency, delivery, gemstone, material, condition, list_price, description, price_label, availability, review_count, shipping_price, list_price_label.

### Do I need to be logged in to anguscoote.com.au?

No. It only uses pages of anguscoote.com.au that are reachable without signing in.

### Does it change anything on anguscoote.com.au, or only read data?

It only reads. It looks things up on anguscoote.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/anguscoote.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/anguscoote.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/anguscoote.com.au/get-product
