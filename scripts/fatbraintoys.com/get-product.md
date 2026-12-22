# Get a Fat Brain Toys product

Automatically get a Fat Brain Toys product on fatbraintoys.com. Read one product of the Fat Brain Toys (US) store from its page URL (as search-products returns it): name, subtitle, SKU, price, price before the discount and the discount badge, stock line, rating and review count, images, the shipping line, the description, and the reviews the page carries. A link to a product that no longer exists fails with cause "not_found".

- Site: fatbraintoys.com
- Address: `reduck/fatbraintoys.com/get-product`
- Updated: 2026-12-19 (v1)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/fatbraintoys.com/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/fatbraintoys.com/get-product
```

## Input

- `url` (string, required): The product page on www.fatbraintoys.com, for example https://www.fatbraintoys.com/toy_companies/fat_brain_toys/my_treasure_keeper_safe_bank.cfm, or its path.

## Output

- `url` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required): Average stars out of 5. Null when nobody rated it.
- `currency` (string | null, required)
- `delivery` (string | null, required): The shipping line of the page, for example "FREE Shipping on Orders of $99+ or $7.99 Shipping".
- `condition` (string | null, required): Null: the store sells new items and states no condition.
- `availability` (string | null, required): The stock line, as the page writes it, for example "In Stock 50+ Units" or "Temporarily Back-Ordered ETA: ...".
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives the shipping price only with a condition on the order total (free from $99).
- `sku` (string | null, optional)
- `gtin` (string | null, optional)
- `brand` (string | null, optional)
- `reviews` (array, optional)
- `subtitle` (string | null, optional)
- `list_price` (number | null, optional): The struck-through price. Null when none.
- `price_text` (string | null, optional)
- `description` (string | null, optional)
- `discount_label` (string | null, optional): The discount badge, for example "20% off!". Null when none.

## FAQ

### What does "Get a Fat Brain Toys product" do?

Read one product of the Fat Brain Toys (US) store from its page URL (as search-products returns it): name, subtitle, SKU, price, price before the discount and the discount badge, stock line, rating and review count, images, the shipping line, the description, and the reviews the page carries. A link to a product that no longer exists fails with cause "not_found".

### How do I automatically get a Fat Brain Toys product on fatbraintoys.com?

Ask an AI agent connected to Reduck to run reduck/fatbraintoys.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fatbraintoys.com/get-product

### Is there a fatbraintoys.com API to get a Fat Brain Toys product?

You do not need one. "Get a Fat Brain Toys product" drives the real fatbraintoys.com pages in a browser, so it works whether or not fatbraintoys.com offers an API for this.

### What information do I need to provide?

Required: url.

### What does it return?

It returns sku, url, gtin, name, brand, price, images, rating, reviews, currency, delivery, subtitle, condition, list_price, price_text, description, availability, review_count, discount_label, shipping_price.

### Do I need to be logged in to fatbraintoys.com?

No. It only uses pages of fatbraintoys.com that are reachable without signing in.

### Does it change anything on fatbraintoys.com, or only read data?

It only reads. It looks things up on fatbraintoys.com and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/fatbraintoys.com/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/fatbraintoys.com/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/fatbraintoys.com/get-product
