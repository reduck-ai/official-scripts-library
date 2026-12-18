# Get Target.com product

Automatically get Target.com product on target.com. Get the details of one Target.com product: price, rating, availability for shipping and its variants.

- Site: target.com
- Address: `reduck/target.com/get-product`
- Updated: 2026-12-17 (v15)
- Author: Reduck AI (reduck)

## About

Give it a product id or link. You get the title, brand, current and regular price, reviews count, barcode, purchase limit, description, images and the other sizes or colors with their ids. Add a US ZIP code to get prices and availability for that area. No account is needed.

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
- `rating` (number | null, required): Average rating out of 5. Null when nobody rated the product.
- `currency` (string | null, required): ISO 4217 code of the currency the page shows the prices in, such as USD.
- `delivery` (string | null, required): The page's shipping line, such as "Arrives by Fri, Dec 18 Ships free - exclusions apply". Null when the page offers no shipping (pickup only, out of stock).
- `condition` (null, required): Always null: Target's product pages show no condition.
- `availability` (string | null, required): The words the page shows about buying the item: its stock line ("Only 3 left"), else "Out of stock" when its button is disabled, else its button ("Add to cart", "Preorder"). Null when the page drew neither.
- `review_count` (integer | null, required): Number of ratings the rating averages (the page's guest ratings). Null when nobody rated the product.
- `shipping_price` (number | null, required): 0 when the page says the item ships free with no minimum order. Null when free shipping takes a membership or an order of $35 or more, or when the page shows no shipping.
- `availability_status` (string | null, required): Target's shipping availability code, e.g. IN_STOCK, OUT_OF_STOCK, PRE_ORDER_SELLABLE.
- `url` (string | null, optional)
- `dpci` (string | null, optional)
- `name` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `images` (array, optional)
- `barcode` (string | null, optional)
- `variants` (array, optional)
- `breadcrumb` (array, optional)
- `highlights` (array, optional)
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `regular_price` (number | null, optional)
- `purchase_limit` (integer | null, optional)
- `written_review_count` (integer | null, optional): Number of written reviews, a part of the ratings.

## FAQ

### What does "Get Target.com product" do?

Fetch one Target.com product page by its id (tcin, as returned by Search Target.com products) or by its product link. Returns title, brand, link, current and regular price in dollars, rating, review_count (the number of ratings behind the rating), written_review_count, availability, availability_status, condition, delivery, shipping_price, barcode, DPCI, purchase limit, description, highlights, images, breadcrumb and the other variants of the same family (size, count, color) each with its own id. availability is the words the page shows about buying the item (its stock line such as "Only 3 left", else the "Out of stock" line it shows beside a disabled button, else its button: "Add to cart", "Preorder"), null when the page does not draw them; availability_status is Target's own shipping status; condition is always null, as Target's product pages show none. delivery is the page's shipping line ("Arrives by Wed, Dec 16 Ships free with Target Circle 360™ or $35 orders - exclusions apply"); shipping_price is 0 when it ships free with no condition, else null. An id that is a family of variants rather than one item fails with an error listing the variant ids. An unknown id fails with an error that says so. When Target answers 403 or 429 with no challenge, it fails with cause "blocked": run it again from another browser. An optional zipCode (5-digit US ZIP) asks for prices and availability for that area.

### How do I automatically get Target.com product on target.com?

Ask an AI agent connected to Reduck to run reduck/target.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/get-product

### Is there a target.com API to get Target.com product?

You do not need one. "Get Target.com product" drives the real target.com pages in a browser, so it works whether or not target.com offers an API for this.

### What information do I need to provide?

Required: product. Optional: zipCode.

### What does it return?

It returns url, dpci, name, tcin, brand, price, images, rating, barcode, currency, delivery, variants, condition, breadcrumb, highlights, price_text, description, availability, review_count, regular_price, purchase_limit, shipping_price, availability_status, written_review_count.

### Do I need to be logged in to target.com?

No. It only uses pages of target.com that are reachable without signing in.

### Does it change anything on target.com, or only read data?

It only reads. It looks things up on target.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/target.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/target.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/target.com/get-product
