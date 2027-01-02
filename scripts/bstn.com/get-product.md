# Get a BSTN product

Automatically get a BSTN product on bstn.com. Reads one product of the BSTN sneaker and streetwear shop (German EU store, prices in EUR) from its page link: name, brand, price, struck-through price, discount, pictures, every size with its stock, the stock line, the delivery line, description and details. Fails with a clear message when the link leads to no product.

- Site: bstn.com
- Address: `reduck/bstn.com/get-product`
- Updated: 2027-01-01 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/bstn.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/bstn.com/get-product
```

## Input

- `url` (string, required): The link of a BSTN product page, as search-products returns it (https://www.bstn.com/eu_de/p/...).

## Output

- `url` (string, required)
- `name` (string, required)
- `id` (string | null, optional)
- `sku` (string | null, optional)
- `badge` (string | null, optional)
- `brand` (string | null, optional)
- `price` (number | null, optional)
- `sizes` (array, optional)
- `coupon` (string | null, optional)
- `gender` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `colorway` (string | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `material` (string | null, optional)
- `ships_to` (string | null, optional)
- `condition` (string | null, optional)
- `list_price` (number | null, optional)
- `description` (string | null, optional)
- `availability` (string | null, optional)
- `review_count` (integer | null, optional)
- `article_number` (string | null, optional)
- `shipping_price` (number | null, optional)
- `discount_percent` (number | null, optional)

## FAQ

### What does "Get a BSTN product" do?

Reads one product of the BSTN sneaker and streetwear shop (German EU store, prices in EUR) from its page link: name, brand, price, struck-through price, discount, pictures, every size with its stock, the stock line, the delivery line, description and details. Fails with a clear message when the link leads to no product.

### How do I automatically get a BSTN product on bstn.com?

Ask an AI agent connected to Reduck to run reduck/bstn.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bstn.com/get-product

### Is there a bstn.com API to get a BSTN product?

You do not need one. "Get a BSTN product" drives the real bstn.com pages in a browser, so it works whether or not bstn.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns id, sku, url, name, badge, brand, price, sizes, coupon, gender, images, rating, colorway, currency, delivery, material, ships_to, condition, list_price, description, availability, review_count, article_number, shipping_price, discount_percent.

### Do I need to be logged in to bstn.com?

No. It only uses pages of bstn.com that are reachable without signing in.

### Does it change anything on bstn.com, or only read data?

It only reads. It looks things up on bstn.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/bstn.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/bstn.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/bstn.com/get-product
