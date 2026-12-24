# Get Krefel product

Automatically get Krefel product on krefel.be. Get one product of Krefel (krefel.be) from its link or its product code, in Dutch or French: name, brand, price in euros, price before the discount and the end of the promotion, pictures, stock or delivery line, rating and review count, badges, category, EAN, the maker's reference and the default warranty. A code Krefel does not know fails with cause "not_found".

- Site: krefel.be
- Address: `reduck/krefel.be/get-product`
- Updated: 2026-12-19 (v3)
- Author: Reduck AI (reduck)

## Run it

Ask an AI agent connected to Reduck over MCP (`https://mcp.reduck.ai/mcp`) to run `reduck/krefel.be/get-product`, or run it from a terminal:

```bash
npx @reduck-ai/cli@latest run --script reduck/krefel.be/get-product
```

## Input

- `url` (string, optional): The product's link on krefel.be, as Search Krefel products gives it.
- `code` (string, optional): The product code (for example 21010776), when no link is given.
- `lang` (string, optional): Language of the site: nl (Dutch) or fr (French). A link's own language wins.

## Output

- `url` (string, required)
- `code` (string, required)
- `name` (string, required)
- `price` (number | null, required)
- `images` (array, required)
- `rating` (number | null, required)
- `currency` (string | null, required)
- `delivery` (string | null, required)
- `condition` (string | null, required)
- `availability` (string | null, required)
- `review_count` (integer | null, required)
- `shipping_price` (number | null, required): Null: the page gives free delivery only from a minimum order.
- `ean` (string | null, optional)
- `brand` (string | null, optional)
- `model` (string | null, optional)
- `badges` (array, optional)
- `seller` (string | null, optional)
- `category` (string | null, optional)
- `warranty` (string | null, optional)
- `list_price` (number | null, optional)
- `can_be_sold` (boolean | null, optional)
- `discount_percent` (number | null, optional)
- `promotion_ends_at` (string | null, optional)

## FAQ

### What does "Get Krefel product" do?

Get one product of Krefel (krefel.be) from its link or its product code, in Dutch or French: name, brand, price in euros, price before the discount and the end of the promotion, pictures, stock or delivery line, rating and review count, badges, category, EAN, the maker's reference and the default warranty. A code Krefel does not know fails with cause "not_found".

### How do I automatically get Krefel product on krefel.be?

Ask an AI agent connected to Reduck to run reduck/krefel.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/krefel.be/get-product

### Is there a krefel.be API to get Krefel product?

You do not need one. "Get Krefel product" drives the real krefel.be pages in a browser, so it works whether or not krefel.be offers an API for this.

### What information do I need to provide?

Optional: url, code, lang.

### What does it return?

It returns ean, url, code, name, brand, model, price, badges, images, rating, seller, category, currency, delivery, warranty, condition, list_price, can_be_sold, availability, review_count, shipping_price, discount_percent, promotion_ends_at.

### Do I need to be logged in to krefel.be?

No. It only uses pages of krefel.be that are reachable without signing in.

### Does it change anything on krefel.be, or only read data?

It only reads. It looks things up on krefel.be and changes nothing there.

### How do I run it?

Ask an AI agent connected to Reduck to run reduck/krefel.be/get-product, or run it from a terminal with the Reduck CLI: npx @reduck-ai/cli@latest run --script reduck/krefel.be/get-product

### Who maintains it?

It is one of Reduck's official scripts.

Source: https://reduck.ai/explore/scripts/reduck/krefel.be/get-product
