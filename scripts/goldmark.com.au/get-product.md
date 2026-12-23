# Get Goldmark product

Automatically get Goldmark product on goldmark.com.au. Read one product of goldmark.com.au (Australia) from its link: item number, name, description, price and price before a discount with the page's labels (Now, Reg., Intro Price, Will be), currency, Sale badge, stock line (Available Now, Available Instore Only), whether it can be added to the bag, colour, size and the sizes the page offers, material, gemstone, pictures, and the rating and reviews when the page shows any. A link to a product that no longer exists fails with cause "not_found".

- Site: goldmark.com.au
- Address: `reduck/goldmark.com.au/get-product`
- Updated: 2026-12-19 (v4)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/goldmark.com.au/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/goldmark.com.au/get-product
```

## Input

- `url` (string, required): The product's link on goldmark.com.au, as url of search-products gives it (https://www.goldmark.com.au/italian-silver-45cm-heart-fob-belcher-necklace-1059072), or its path.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): The average of the reviews the page shows; null when it shows none.
- `currency` (string | null, required)
- `delivery` (string | null, required): Null: the product page shows no delivery line.
- `condition` (string | null, required): Null: Goldmark sells new items and states no condition.
- `availability` (string | null, required): The stock line of the page (Available Now, Available Instore Only).
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the product page shows no delivery price.
- `id` (string | null, optional): Goldmark's item number, as the page writes it (ITEM 1059072).
- `size` (string | null, optional)
- `badge` (string | null, optional): The flag on the picture (Sale).
- `sizes` (array, optional): The sizes the page offers; each is a product of its own.
- `colour` (string | null, optional)
- `reviews` (array, optional)
- `gemstone` (string | null, optional)
- `in_stock` (boolean | null, optional)
- `material` (string | null, optional)
- `list_price` (number | null, optional): The crossed price the page shows beside a reduced one (Reg., Will be).
- `description` (string | null, optional)
- `price_label` (string | null, optional): The page's words before the price (Now, Intro Price).
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get Goldmark product" do?

Read one product of goldmark.com.au (Australia) from its link: item number, name, description, price and price before a discount with the page's labels (Now, Reg., Intro Price, Will be), currency, Sale badge, stock line (Available Now, Available Instore Only), whether it can be added to the bag, colour, size and the sizes the page offers, material, gemstone, pictures, and the rating and reviews when the page shows any. A link to a product that no longer exists fails with cause "not_found".

### How do I automatically get Goldmark product on goldmark.com.au?

Ask an AI agent connected to Reduck to run reduck/goldmark.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goldmark.com.au/get-product

### Is there a goldmark.com.au API to get Goldmark product?

You do not need one. "Get Goldmark product" drives the real goldmark.com.au pages in a browser, so it works whether or not goldmark.com.au offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, size, badge, price, sizes, colour, images, rating, reviews, currency, delivery, gemstone, in_stock, material, condition, list_price, description, price_label, availability, review_count, shipping_price, list_price_label.

### Do I need to be logged in to goldmark.com.au?

No. It only uses pages of goldmark.com.au that are reachable without signing in.

### Does it change anything on goldmark.com.au, or only read data?

It only reads. It looks things up on goldmark.com.au and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/goldmark.com.au/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/goldmark.com.au/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/goldmark.com.au/get-product
