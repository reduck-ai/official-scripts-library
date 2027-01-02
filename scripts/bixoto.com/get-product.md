# Get a Bixoto product

Automatically get a Bixoto product on bixoto.com. Reads one product page of Bixoto's Spanish store (bixoto.com/es) from its link: name, reference, brand, price, recommended price struck through and the saving, offer badge, stock, delivery line and estimate, pictures, description, EAN and breadcrumbs. Prices are in euros, VAT included. The page gives delivery only as free above a basket amount, so the shipping price is left empty. A link to a product that no longer exists is refused.

- Site: bixoto.com
- Address: `reduck/bixoto.com/get-product`
- Updated: 2027-01-01 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bixoto.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bixoto.com/get-product
```

## Input

- `url` (string, required): The link of a Bixoto product page, as search-products returns it, e.g. https://bixoto.com/es/p/cecotec-powerdrill-850-keyless-b14kn8bpvn.

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `ean` (string | null, optional)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `coupon` (null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `reviews` (array, optional)
- `savings` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `shipping` (string | null, optional)
- `ships_to` (null, optional)
- `condition` (null, optional)
- `list_price` (number | null, optional)
- `price_text` (string | null, optional)
- `breadcrumbs` (array, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `delivery_notice` (string | null, optional)
- `list_price_label` (string | null, optional)

## FAQ

### What does "Get a Bixoto product" do?

Reads one product page of Bixoto's Spanish store (bixoto.com/es) from its link: name, reference, brand, price, recommended price struck through and the saving, offer badge, stock, delivery line and estimate, pictures, description, EAN and breadcrumbs. Prices are in euros, VAT included. The page gives delivery only as free above a basket amount, so the shipping price is left empty. A link to a product that no longer exists is refused.

### How do I automatically get a Bixoto product on bixoto.com?

Ask an AI agent connected to Reduck to run reduck/bixoto.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bixoto.com/get-product

### Is there a bixoto.com API to get a Bixoto product?

You do not need one. "Get a Bixoto product" drives the real bixoto.com pages in a browser, so it works whether or not bixoto.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, ean, url, name, badge, brand, price, coupon, images, rating, reviews, savings, currency, delivery, shipping, ships_to, condition, list_price, price_text, breadcrumbs, description, availability, review_count, shipping_price, delivery_notice, list_price_label.

### Do I need to be logged in to bixoto.com?

No. It only uses pages of bixoto.com that are reachable without signing in.

### Does it change anything on bixoto.com, or only read data?

It only reads. It looks things up on bixoto.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bixoto.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bixoto.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bixoto.com/get-product
