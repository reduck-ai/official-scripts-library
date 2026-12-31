# Get Accessories4less product

Automatically get Accessories4less product on accessories4less.com. Read one product of accessories4less.com, a US home audio shop, from its URL or its item id (as search-products returns it). Returns its name, brand, item number, price and the struck-through price of a sale, the price unit (Each, Pair, PKG), condition (New, Open Box, Refurbished, Recertified), availability, warranty, manufacturer part number, the shop's free shipping line, pictures, breadcrumb, description, specifications and the rating, with the other product fields. The shop takes no delivery place, so the script takes no postcode or country. An id or URL that the shop does not know fails with a not_found error.

- Site: accessories4less.com
- Address: `reduck/accessories4less.com/get-product`
- Updated: 2026-12-30 (v2)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/accessories4less.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/accessories4less.com/get-product
```

## Input

- `id` (string, optional): The item id in the product URL (for example kefkube12mie-a), as search-products returns it. Used when url is not given.
- `url` (string, optional): The product's URL on accessories4less.com, as search-products returns it.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `id` (string | null, optional)
- `mpn` (string | null, optional)
- `sku` (string | null, optional)
- `brand` (string | null, optional)
- `coupon` (string | null, optional)
- `images` (array, optional)
- `rating` (number | null, optional)
- `currency` (string | null, optional)
- `delivery` (string | null, optional)
- `ships_to` (string | null, optional)
- `warranty` (string | null, optional)
- `condition` (string | null, optional)
- `breadcrumb` (array, optional)
- `list_price` (number | null, optional): The struck-through price beside a sale price, null when none.
- `price_text` (string | null, optional): The price as the page writes it, with its unit.
- `description` (string | null, optional)
- `availability` (string | null, optional): The stock line of the page, for example "IN STOCK, ships out in 1-2 Business Days." or "Currently unavailable SOLD OUT!".
- `review_count` (integer | null, optional)
- `shipping_price` (number | null, optional)
- `specifications` (string | null, optional)
- `list_price_text` (string | null, optional)
- `condition_details` (string | null, optional): The text of the page's Item Condition tab.

## FAQ

### What does "Get Accessories4less product" do?

Read one product of accessories4less.com, a US home audio shop, from its URL or its item id (as search-products returns it). Returns its name, brand, item number, price and the struck-through price of a sale, the price unit (Each, Pair, PKG), condition (New, Open Box, Refurbished, Recertified), availability, warranty, manufacturer part number, the shop's free shipping line, pictures, breadcrumb, description, specifications and the rating, with the other product fields. The shop takes no delivery place, so the script takes no postcode or country. An id or URL that the shop does not know fails with a not_found error.

### How do I automatically get Accessories4less product on accessories4less.com?

Ask an AI agent connected to Reduck to run reduck/accessories4less.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/accessories4less.com/get-product

### Is there a accessories4less.com API to get Accessories4less product?

You do not need one. "Get Accessories4less product" drives the real accessories4less.com pages in a browser, so it works whether or not accessories4less.com offers an API for this.

### What information do I need to provide?

Optional: id, url.

### What does it return?

It returns id, mpn, sku, url, name, brand, price, coupon, images, rating, currency, delivery, ships_to, warranty, condition, breadcrumb, list_price, price_text, description, availability, review_count, shipping_price, specifications, list_price_text, condition_details.

### Do I need to be logged in to accessories4less.com?

No. It only uses pages of accessories4less.com that are reachable without signing in.

### Does it change anything on accessories4less.com, or only read data?

It only reads. It looks things up on accessories4less.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/accessories4less.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/accessories4less.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/accessories4less.com/get-product
