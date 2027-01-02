# Get Comet product

Automatically get Comet product on comet.co.uk. Read one product of Comet (comet.co.uk, the UK electricals and appliances marketplace) from its URL, as Search Comet products returns it (a refurbished offer keeps its condition in the URL). Returns id, url, name, brand, category path, price, list_price (the "Was" price), currency (GBP), images, availability (the stock line), condition ("Refurbished", null for a new offer), rating, review_count, the count of reviews per star and the reviews the page shows, delivery (cost and dates) with shipping_price (0 when it is free), the seller, the options (colour, size…) with the selected one, the summary points, description, product codes and specifications. Comet delivers in the United Kingdom and names no place, so ships_to is null. A product that no longer exists, or a link that opens another product, fails with cause not_found.

- Site: comet.co.uk
- Address: `reduck/comet.co.uk/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/comet.co.uk/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/comet.co.uk/get-product
```

## Input

- `url` (string, required): The product page, e.g. https://www.comet.co.uk/p/apple-iphone-17-256gb-63-black~p155162816/

## Output

- `id` (string, required)
- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `coupon` (string | null, required): Null: Comet's product page shows none.
- `images` (array, required)
- `rating` (number | null, required): Stars out of 5, null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `ships_to` (string | null, required): Null: Comet names no delivery place. Delivery is in the United Kingdom.
- `condition` (string | null, required): "Refurbished" when the page says so, null for a new offer.
- `list_price` (number | null, required): The "Was" price beside price, null when the page shows none.
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required)
- `brand` (string | null, optional)
- `badges` (array, optional): The tags under the name, such as "Star Buy".
- `seller` (string | null, optional)
- `options` (array, optional)
- `reviews` (array, optional): The reviews the page shows first, 20 at most.
- `summary` (array, optional)
- `category` (string | null, optional)
- `listing_id` (string | null, optional)
- `price_text` (string | null, optional)
- `seller_url` (string | null, optional)
- `description` (string | null, optional)
- `specifications` (array, optional): The rows of the page's tables: product code (OPC), codes such as the EAN, rank and features.
- `rating_breakdown` (array, optional)

## FAQ

### What does "Get Comet product" do?

Read one product of Comet (comet.co.uk, the UK electricals and appliances marketplace) from its URL, as Search Comet products returns it (a refurbished offer keeps its condition in the URL). Returns id, url, name, brand, category path, price, list_price (the "Was" price), currency (GBP), images, availability (the stock line), condition ("Refurbished", null for a new offer), rating, review_count, the count of reviews per star and the reviews the page shows, delivery (cost and dates) with shipping_price (0 when it is free), the seller, the options (colour, size…) with the selected one, the summary points, description, product codes and specifications. Comet delivers in the United Kingdom and names no place, so ships_to is null. A product that no longer exists, or a link that opens another product, fails with cause not_found.

### How do I automatically get Comet product on comet.co.uk?

Ask an AI agent connected to Reduck to run reduck/comet.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comet.co.uk/get-product

### Is there a comet.co.uk API to get Comet product?

You do not need one. "Get Comet product" drives the real comet.co.uk pages in a browser, so it works whether or not comet.co.uk offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, url, name, brand, price, badges, coupon, images, rating, seller, options, reviews, summary, category, currency, delivery, ships_to, condition, list_price, listing_id, price_text, seller_url, description, availability, review_count, shipping_price, specifications, rating_breakdown.

### Do I need to be logged in to comet.co.uk?

No. It only uses pages of comet.co.uk that are reachable without signing in.

### Does it change anything on comet.co.uk, or only read data?

It only reads. It looks things up on comet.co.uk and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/comet.co.uk/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/comet.co.uk/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/comet.co.uk/get-product
