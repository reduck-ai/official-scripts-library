# Get G2 product profile

Automatically get G2 product profile on g2.com. Get a G2 product profile: rating, review count, pricing tiers, and pros and cons from user reviews.

- Site: g2.com
- Address: `reduck/g2.com/get-product`
- Updated: 2026-12-07 (v9)
- Author: Reduck AI (reduck)

## About

Use it to compare software before you choose one. You get the vendor, the star rating, the review count, the names of the pricing tiers, and the pros and cons themes with their mention counts. If G2 does not know the slug, the error points to g2.com/search_products. No account is needed.

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/g2.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/g2.com/get-product
```

## Input

- `slug` (string, required): G2 product slug, e.g. 'jira' or 'notion' (from search_products)

## Output

- `price` (number | null, required): Null: the page shows no price for the product as a whole.
- `images` (array, required): Empty: the script does not read the pictures.
- `currency` (string, required): The currency of price, as a code: USD.
- `url` (string, optional)
- `cons` (array, optional)
- `name` (string | null, optional)
- `pros` (array, optional)
- `slug` (string, optional)
- `found` (boolean, optional): Always true: a slug that does not exist on G2 fails with an error instead.
- `rating` (number | null, optional)
- `vendor` (string | null, optional)
- `vendor_url` (string | null, optional)
- `review_count` (integer | null, optional)
- `pricing_tiers` (array, optional)

## FAQ

### What does "Get G2 product profile" do?

Fetch a G2 product's profile by slug: vendor, star rating, review count, pricing tier names, and pros/cons themes with mention counts drawn from real user reviews. A slug G2 does not know fails with an error that points to g2.com/search_products. G2's bot check blocks Reduck cloud browsers. Run this script on a paired browser.

### How do I automatically get G2 product profile on g2.com?

Ask an AI agent connected to Reduck to run reduck/g2.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/g2.com/get-product

### Is there a g2.com API to get G2 product profile?

You do not need one. "Get G2 product profile" drives the real g2.com pages in a browser, so it works whether or not g2.com offers an API for this.

### What information do I need to provide?

Required: slug.

### What does it return?

It returns url, cons, name, pros, slug, found, price, images, rating, vendor, currency, vendor_url, review_count, pricing_tiers.

### Do I need to be logged in to g2.com?

No. It only uses pages of g2.com that are reachable without signing in.

### Does it change anything on g2.com, or only read data?

It only reads. It looks things up on g2.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/g2.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/g2.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/g2.com/get-product
