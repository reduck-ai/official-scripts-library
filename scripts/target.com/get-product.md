# Get Target.com product

Automatically get Target.com product on target.com. Fetch one Target.com product page by its id (tcin, as returned by Search Target.com products) or by its product link. Returns title, brand, link, current and regular price in dollars, rating, rating and review counts, availability for shipping, barcode, DPCI, purchase limit, description, highlights, images, breadcrumb and the other variants of the same family (size, count, color) each with its own id. An id that is a family of variants rather than one item fails with an error listing the variant ids. An unknown id fails with an error that says so. An optional zipCode (5-digit US ZIP) asks for prices and availability for that area.

- Site: target.com
- Address: `reduck/target.com/get-product`
- Updated: 2026-11-28 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/target.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/target.com/get-product
```

## Input

- `product` (string, required): Target product id (tcin, for example 53274278) or a www.target.com product link containing /A-<id>.
- `zipCode` (string | null, optional): Optional 5-digit US ZIP code to see prices and availability for that area. Omit to use the browser's own location.

## Output

- `tcin` (string, required)
- `url` (string | null, optional)
- `dpci` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `title` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `barcode` (string | null, optional)
- `variants` (array, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `rating_count` (integer | null, optional)
- `review_count` (integer | null, optional)
- `regular_price` (number | null, optional)
- `purchase_limit` (integer | null, optional)

## FAQ

### What does "Get Target.com product" do?

Fetch one Target.com product page by its id (tcin, as returned by Search Target.com products) or by its product link. Returns title, brand, link, current and regular price in dollars, rating, rating and review counts, availability for shipping, barcode, DPCI, purchase limit, description, highlights, images, breadcrumb and the other variants of the same family (size, count, color) each with its own id. An id that is a family of variants rather than one item fails with an error listing the variant ids. An unknown id fails with an error that says so. An optional zipCode (5-digit US ZIP) asks for prices and availability for that area.

### How do I automatically get Target.com product on target.com?

Ask an AI agent connected to Reduck to run reduck/target.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/get-product

### Is there a target.com API to get Target.com product?

You do not need one. "Get Target.com product" drives the real target.com pages in a browser, so it works whether or not target.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, dpci, tcin, brand, price, title, images, rating, barcode, variants, breadcrumb, highlights, price_text, description, availability, rating_count, review_count, regular_price, purchase_limit.

### Do I need to be logged in to target.com?

No. It only uses pages of target.com that are reachable without signing in.

### Does it change anything on target.com, or only read data?

It only reads. It looks things up on target.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/target.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/target.com/get-product
